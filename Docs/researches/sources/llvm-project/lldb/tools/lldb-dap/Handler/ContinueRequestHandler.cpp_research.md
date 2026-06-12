# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/ContinueRequestHandler.cpp

## Purpose
Handles DAP `continue` by resuming all threads or one thread.

## Important APIs/data structures
Uses `ContinueArguments`, `ContinueResponseBody`, `SBProcess`, `SBThread`, and `SBError`.

## Control flow
Validates the process is stopped. If `singleThread` is set, resumes the requested thread; otherwise continues the whole process. Returns whether all threads continued.

## Dependencies
Depends on `DAP`, request framework, `LLDBUtils`, protocol requests, and LLDB process/thread APIs.

## Integration points
Event thread later emits `continued` and subsequent `stopped` events. `DAP::WillContinue` clears variable references on running transitions.

## Risks
Single-thread resume requires a valid thread ID and may not behave uniformly across platforms/backends.

## Test/build signals
Tests should cover not-stopped errors, all-thread continue, single-thread resume, invalid thread behavior, and response `allThreadsContinued`.
