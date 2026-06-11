# Research: sources/llvm-project/llvm/lib/Support/LSP/Protocol.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/LSP/Protocol.cpp`
- Purpose: central JSON serialization/deserialization layer for LLVM’s LSP types, plus URI/path conversion and text-document patch application.
- Important symbols: `mapOptOrNull()` treats missing and `null` as equivalent; `URIForFile::{fromURI,fromFile,scheme,registerSupportedScheme}`; many `fromJSON`/`toJSON` overloads; `TextDocumentContentChangeEvent::applyTo`; `adjustKindToCapability`.
- Dependencies/integration: built on `llvm::json`, `SourceMgr`, `MemoryBuffer`, `sys::path`, and `raw_ostream`; this is the glue between wire-format JSON-RPC payloads and in-memory LSP structs used by clients/servers.
- Risks/study notes: URI parsing is byte/percent based and platform-sensitive (`file`, `test`, Windows drive/UNC handling). Several enum decoders accept raw integers with minimal validation. `applyTo()` depends on `Range::getAsSMRange()` correctness, so malformed ranges fail patching rather than partially applying.
