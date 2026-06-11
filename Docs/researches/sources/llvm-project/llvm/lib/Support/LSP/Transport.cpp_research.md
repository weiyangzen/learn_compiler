# Research: sources/llvm-project/llvm/lib/Support/LSP/Transport.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/LSP/Transport.cpp`
- Purpose: JSON-RPC/LSP transport over streams, including framing, parsing, dispatch, and reply/error encoding.
- Important symbols: `Reply` enforces single-send on request handlers; `MessageHandler::{onNotify,onCall,onReply}`; `JSONTransport::{notify,call,reply,run,sendMessage,handleMessage}`; `JSONTransportInputOverFile::{readStandardMessage,readDelimitedMessage}`.
- Dependencies/integration: depends on `llvm::json`, `LSPError`, `Logging`, and file-backed input/output streams; it sits directly between LSP protocol objects and byte streams.
- Risks/study notes: the `Reply` comment promises an automatic error reply if nothing is sent, but no destructor-based fallback is visible here. `handleMessage()` rejects malformed envelopes by returning `false`, which causes the main loop to stop quietly. Delimited input mode is test-oriented only.
