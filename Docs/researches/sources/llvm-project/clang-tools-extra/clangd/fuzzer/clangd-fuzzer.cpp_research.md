# Research: sources/llvm-project/clang-tools-extra/clangd/fuzzer/clangd-fuzzer.cpp

## Purpose
`clangd-fuzzer.cpp` implements the fuzz entry point that feeds arbitrary input to clangd as delimited JSON-RPC/LSP traffic. It exercises `ClangdLSPServer` message handling and server setup against malformed or unexpected protocol streams.

## Important APIs/data structures
The entry point is `extern "C" int LLVMFuzzerTestOneInput(uint8_t *Data, size_t Size)`. It uses `fmemopen`, `newJSONTransport` with `JSONStreamStyle::Delimited`, `RealThreadsafeFS`, `CodeCompleteOptions`, `ClangdLSPServer::Options`, and `ClangdLSPServer::run`.

## Control flow
Empty inputs return immediately. Non-empty input is opened as an in-memory file, wrapped in a delimited JSON transport with output discarded to `llvm::nulls`, and used to construct a clangd LSP server with snippets disabled and directory-based compilation database disabled. `LSPServer.run()` processes the fuzzed transport until it exits.

## Dependencies
The file depends on `ClangdLSPServer.h`, `ClangdServer.h`, `support/ThreadsafeFS.h`, C `cstdio`, and Linux `fmemopen` availability noted by the comment.

## Integration points
It is built by the fuzzer CMake target and can be driven by libFuzzer, oss-fuzz, or the dummy main. It uses the same transport abstraction as normal clangd, but in delimited mode to make input framing fuzzable.

## Risks
`fmemopen` is non-portable, so the fuzzer is effectively Linux-oriented. The fuzzer disables some environment-dependent features, so it may not cover directory compilation database behavior or snippet formatting paths. It does not close `In` explicitly in the visible code, relying on process/fuzzer lifecycle and owned transport behavior.

## Test/build signals
Build success requires clangd server and transport dependencies to link into a fuzzer target. Runtime fuzzing should watch for crashes, sanitizer errors, assertion failures, and hangs while processing generated LSP streams.
