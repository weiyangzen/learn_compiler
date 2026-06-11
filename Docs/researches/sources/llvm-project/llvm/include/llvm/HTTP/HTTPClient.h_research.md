# Research: sources/llvm-project/llvm/include/llvm/HTTP/HTTPClient.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/HTTP/HTTPClient.h`
- Purpose: declaration of a minimal outbound HTTP client abstraction.
- Important symbols: `HTTPMethod` (currently only `GET`), `HTTPRequest`, `HTTPResponseHandler`, `HTTPClient`.
- Dependencies: LLVM `SmallString`, `SmallVector`, `Error`, `MemoryBuffer`, plus `<chrono>` and `<optional>`. Backend state is conditionally stored as `void *Handle` under `LLVM_ENABLE_CURL` or `_WIN32`.
- Integration role: provides a cross-platform request/streaming-response API with explicit initialization lifecycle and pluggable body-chunk handling.
- Risks: feature availability is compile-time gated; global init/cleanup must run single-threaded; `PinnedCertFingerprint` is documented as WinHTTP-only; only `GET` is modeled in the visible enum, so API surface is intentionally narrow.
- Study notes: `HTTPResponseHandler` is body-stream oriented and can abort transfer by returning `Error`. `responseCode()` is stateful on the client instance rather than returned from `perform`.
