# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/ResponseHandler.h

## Purpose
Declares reverse-response handlers for DAP requests initiated by the adapter.

## Important APIs/data structures
Defines abstract `ResponseHandler` with command and sequence ID, plus `UnknownResponseHandler` and `LogFailureResponseHandler`.

## Control flow
Handlers are stored in `DAP::inflight_reverse_requests` and invoked when a matching client response arrives.

## Dependencies
Uses LLVM string refs, JSON values, and expected/error support.

## Integration points
Integrated with `DAP::SendReverseRequest` for `runInTerminal` and `startDebugging`.

## Risks
The stored `llvm::StringRef m_command` must refer to storage that remains valid for the handler lifetime. Current call sites pass string literals.

## Test/build signals
Build validates abstract call signatures. Reverse-request tests should cover known, unknown, failed, and missing responses.
