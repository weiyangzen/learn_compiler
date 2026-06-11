# Research: sources/llvm-project/llvm/lib/HTTP/HTTPClient.cpp

Source group: `group-006342-a98abfa2a7d5`
Grouped report: `Docs/researches/groups/group-006342-a98abfa2a7d5_research.md`

## `sources/llvm-project/llvm/lib/HTTP/HTTPClient.cpp`
- Purpose: HTTP client implementation with three build-dependent backends: libcurl, WinHTTP, or a stub.
- Important symbols:
  - `HTTPRequest` stores URL by value; `operator==` compares URL, method, redirect flag, and pinned fingerprint.
  - `HTTPClient::initialize`/`cleanup` manage global backend lifecycle; `ManagedStatic<HTTPClientCleanup>` guarantees cleanup at shutdown.
  - libcurl path:
    - `CurlHTTPRequest` accumulates callback errors.
    - `curlWriteFunction` streams response chunks through `HTTPResponseHandler::handleBodyChunk`.
    - `perform` supports GET only, sets URL, redirects, headers, and returns joined transport/handler errors.
  - WinHTTP path:
    - `WinHTTPSession` owns session/connect/request handles and response code.
    - `parseURL` manually splits `http[s]://host[:port]/path`.
    - `VerifyTLSCertWinHTTP` enforces SHA-256 pin matching when configured.
    - `perform` validates headers against CR/LF injection, configures TLS1.2/1.3, redirect policy, optional pinned-cert bypass, and streams body chunks.
  - stub path: `isAvailable=false`; operational methods `llvm_unreachable`.
- Dependencies: LLVM `Error`/`Errc`, `ManagedStatic`, optional libcurl, Windows WinHTTP/Crypto APIs, UTF conversion helpers.
- Integration role: provides the transport used by higher-level HTTP consumers and the response streaming interface consumed by `StreamedHTTPResponseHandler`.
- Risks:
  - curl backend has no pinned-certificate logic visible here, while WinHTTP does;
  - `parseURL` is simplistic and does not look like a full URI parser;
  - stub backend compiles but crashes if used without checking `isAvailable()`;
  - backend behavior differs materially across platforms, especially redirects, TLS, and protocol support.
- Study notes:
  - body handling is streaming-first: the client never assumes full buffering.
  - WinHTTP intentionally allows self-signed certs only when a fingerprint is pinned, then performs manual post-response verification.
