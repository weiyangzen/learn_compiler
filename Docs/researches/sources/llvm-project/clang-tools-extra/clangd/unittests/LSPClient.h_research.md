# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/LSPClient.h

## Purpose
This header declares `LSPClient`, a test-only client library for talking to `ClangdLSPServer` through the clangd `Transport` abstraction. It exposes asynchronous call handling, notification sending/recording, common document lifecycle helpers, and access to the underlying transport.

## Important APIs/Data Structures
- `class LSPClient` owns an opaque `std::unique_ptr<TransportImpl>`.
- Nested `CallResult` stores an optional `Expected<json::Value>`, a mutex, and a condition variable.
- `CallResult::take()` blocks for a reply and returns result-or-error.
- `CallResult::takeValue()` unwraps a successful result while reporting test failures for errors.
- `call()`, `notify()`, `stop()`, and `transport()` are the core transport-driving methods.
- `expectServerCall()`, `takeNotifications()`, and `takeCallParams()` support assertions on server output.
- `uri()`, `documentID()`, `didOpen()`, `didChange()`, `didClose()`, `sync()`, and `diagnostics()` are LSP convenience helpers.

## Control Flow
The header defines the public contract used by tests: construct an `LSPClient`, pass `transport()` to a server, enqueue calls or notifications, wait on `CallResult` for replies, inspect server notifications/calls, and stop the transport when done. Actual queueing and synchronization are implemented in the `.cpp` file.

## Dependencies
The header depends on LLVM `StringRef`, `Error`, and `JSON`, plus C++ threading, memory, optional, and vector headers. It forward-declares `Transport` to keep the interface lightweight.

## Integration Points
The class is part of clangd unittest infrastructure and is intended for in-process LSP server tests. Relative paths passed to URI/document helpers are normalized through test filesystem conventions in the implementation.

## Risks
- The move constructor and move assignment are deleted, so tests must manage object lifetime by stable storage.
- `CallResult::set()` is private and only `TransportImpl` can fulfill replies, preserving invariants but coupling the implementation to the nested type.
- Users must call `stop()` to let server loops terminate cleanly.

## Test/Build Signals
Compilation of this header and downstream LSP tests confirms the test client API remains compatible with clangd's transport and protocol layers.
