# Research: sources/llvm-project/llvm/include/llvm/Support/LSP/Transport.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/LSP/Transport.h`
Purpose: JSON-RPC transport layer for LSP, handling framed message IO and dispatch. Important symbols: `JSONStreamStyle`, `JSONTransportInput` abstraction, `JSONTransportInputOverFile`, `JSONTransport` send/run methods, `MessageHandler` with handler registration templates, outgoing request/notification builders, response-handler map, and generic JSON decoding helper `parse<T>()`. Dependencies: `JSON.h`, `LSP/Logging.h`, `LSP/Protocol.h`, `FormatAdapters`, `StringMap`, `unique_function`, mutexes, and `raw_ostream`. Integration role: the runtime glue between stdin/stdout JSON streams and typed protocol handlers, including reply correlation for client-initiated and server-initiated traffic. Risks/study notes: response correlation keys are stringified JSON IDs via `debugString(Id)`, so any change in printing behavior would be dangerous; concurrency is partially managed with separate output/response mutexes; malformed messages become `LSPError` via JSON path context, which is good for diagnostics but depends on robust framing code in implementation.
