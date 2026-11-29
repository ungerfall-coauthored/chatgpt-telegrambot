# Bot sequence diagrams

These diagrams describe the Azure Functions host. The polling worker calls
`UpdateHandler` directly; it does not run the webhook, durable-history capture,
indexing, or on-this-day functions shown here. See
[Azure setup](azure-setup.md) for configuration, consent, limits, and deployment.

## Incoming messages and historical questions

```mermaid
sequenceDiagram
    actor User
    participant TG as Telegram
    participant Webhook as Azure Function webhook
    participant Queue as Service Bus updates queue
    participant Capture as HistoryCapture
    participant Handler as UpdateHandler
    participant Cosmos as Cosmos DB
    participant Decision as Optional decision model
    participant AI as Azure OpenAI chat
    participant Tools as History tools
    participant Embed as Azure OpenAI embeddings

    User->>TG: Message or edit
    TG->>Webhook: Update with webhook secret
    alt Secret valid and update parsed
        Webhook->>Queue: Queue update
        Webhook-->>TG: HTTP 200
        Queue->>Capture: Process update
        opt Eligible update in history-enabled chat
            Capture->>Cosmos: Check consent; save original and indexing work
        end
        Capture->>Handler: Handle update
        Handler->>Handler: Check chat authorization
        Handler->>Cosmos: Acquire conversation receipt
        opt Not explicitly addressed and policy enabled
            Handler->>Decision: Decide whether to respond
            Decision-->>Handler: Decision
        end
        alt Reply required
            Handler->>Cosmos: Read relevant rolling context
            Handler->>AI: Chat completion
            opt Authorized, user-requested history tool calls
                loop Model requests a tool within limits
                    AI-->>Handler: Tool call
                    Handler->>Tools: Execute with chat, user and topic scope
                    alt SQL, get, activity or coverage
                        Tools->>Cosmos: Read canonical records or counters
                    else Semantic search
                        Tools->>Embed: Embed query
                        Embed-->>Tools: Query vector
                        Tools->>Cosmos: Vector candidates; validate originals and consent
                    end
                    Tools-->>AI: Results or safe error feedback
                end
            end
            AI-->>Handler: Response
            Handler->>TG: Send reply
            TG-->>User: Reply
            Handler->>Cosmos: Save rolling context and complete receipt
        else No reply
            Handler->>Cosmos: Save rolling context and complete receipt
        end
    else Invalid secret
        Webhook-->>TG: HTTP 401
    end
```

The diagram omits command-specific paths, privacy commands and error handling.
Durable capture and history tools are opt-in. Tool use is restricted to the
authorized reader and an enabled chat; unsolicited replies do not retrieve
history. Semantic search is approximate and cannot establish complete counts.
The rolling conversation context and durable archive are distinct Cosmos data.

## Import and asynchronous indexing

```mermaid
sequenceDiagram
    actor Operator
    participant Import as Export importer
    participant Capture as Live capture
    participant Cosmos as Cosmos DB archive
    participant Dispatch as DispatchHistory timer
    participant Queue as Service Bus history queue
    participant Index as IndexHistory
    participant Embed as Azure OpenAI embeddings

    Operator->>Import: Import Telegram Desktop export
    Import->>Cosmos: Save canonical records, checkpoint and work
    Capture->>Cosmos: Save eligible live originals and work
    loop Pending hour/topic work
        Dispatch->>Cosmos: Find and lease pending work
        Dispatch->>Queue: Send work reference and version
        Queue->>Index: Deliver work reference
        Index->>Cosmos: Read originals and current consent
        opt Eligible nonempty text chunks
            Index->>Embed: Embed chunks
            Embed-->>Index: Vectors
        end
        Index->>Cosmos: Save chunks; recheck and activate versioned manifest
    end
```

Import completion and index completion are separate. Canonical originals can
be queried before indexing finishes; only semantic search depends on indexed
chunks. Edits and consent changes can invalidate or replace indexed work.

## Daily on-this-day recap

```mermaid
sequenceDiagram
    participant Timer as Azure Functions timer
    participant Recap as OnThisDay
    participant Cosmos as Cosmos DB
    participant AI as Azure OpenAI summary
    participant TG as Telegram
    actor Group

    Timer->>Recap: 09:00 UTC
    Recap->>Cosmos: Check receipt, budget and consent
    loop Each previous year from earliest eligible export
        Recap->>Cosmos: Read all eligible imported text for local day
        opt Nonempty batch within limits
            Recap->>AI: One summary request for that year
            AI-->>Recap: Short paragraph
        end
    end
    Recap->>Cosmos: Claim daily delivery receipt
    loop Each Telegram send
        Recap->>Cosmos: Recheck consent generations
        Recap->>TG: Send recap or next part
        TG-->>Group: Heading and expandable details where supported
    end
```

The recap is opt-in and queries imported originals directly; it does not use
the vector index or include live-captured originals. Empty or oversized days
are reported without a model request. The UTC schedule assumes the hosted
timer is configured for UTC. Delivery after a claimed receipt is not
automatically retried when its outcome is uncertain.
