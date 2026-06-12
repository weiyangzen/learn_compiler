# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/LSPClient.cpp

## Purpose
This file implements a reusable in-process LSP client for clangd server tests. It provides a `Transport` implementation that queues client-to-server calls/notifications, records server-to-client notifications/calls, pairs replies with request IDs, and offers convenience helpers for common text document operations.

## Important APIs/Data Structures
- `LSPClient::CallResult` is a promise-like object storing one `Expected<json::Value>` reply behind a mutex and condition variable.
- `LSPClient::TransportImpl` subclasses `Transport` and implements `reply`, `notify`, `call`, and `loop`.
- `Actions` is a queue of closures that drive server handler callbacks from the transport loop.
- `CallResults` is a deque indexed by JSON integer request IDs.
- `Notifications` and `Calls` are `StringMap<vector<json::Value>>` recorders for server output.
- Public helpers include `call()`, `notify()`, `expectServerCall()`, `takeNotifications()`, `takeCallParams()`, `stop()`, `uri()`, `documentID()`, `didOpen()`, `didChange()`, `didClose()`, `sync()`, and `diagnostics()`.

## Control Flow
Client calls allocate a call slot, enqueue a closure that invokes `MessageHandler::onCall`, and return the associated `CallResult`. Notifications enqueue `onNotify`. The transport `loop()` blocks until actions arrive and exits when a null action is enqueued by `stop()`. Server replies resolve `CallResult`s by numeric ID. Server notifications and expected calls are recorded for later inspection. `diagnostics()` sends a `sync` request, consumes recent publish-diagnostics notifications in reverse order, and returns the newest diagnostics for the requested URI.

## Dependencies
The implementation depends on `LSPClient.h`, `Protocol.h`, `TestFS.h`, `Transport.h`, clangd logging/threading helpers, LLVM JSON/path/string utilities, and gtest failure reporting.

## Integration Points
This helper is used by `ClangdLSPServer`-style tests that need a deterministic in-process client/transport rather than real JSON byte streams. It bridges clangd's `Transport` abstraction with test expectations and LSP text document shorthands.

## Risks
- `CallResult::take()` has a hard 60-second timeout; hung server loops become long test stalls.
- Unexpected server-to-client calls become test failures unless explicitly allowed via `expectServerCall()`.
- `diagnostics()` depends on the `sync` protocol extension and publish-diagnostics notification shape.
- Thread synchronization is central; misuse can cause blocked tests or duplicate-reply failures.

## Test/Build Signals
This file has no direct tests in itself, but successful builds and downstream LSP server tests signal that the fake transport and helpers compile and behave correctly.
