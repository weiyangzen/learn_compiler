# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/CancelRequestHandler.cpp

## Purpose
Handles DAP `cancel` requests.

## Important APIs/data structures
Uses `CancelArguments` and DAP cancellation bookkeeping through `ClearCancelRequest`.

## Control flow
The actual cancellation detection is in `DAP::Loop` and `BaseRequestHandler::Run`; this handler clears the tracked cancellation request once the cancel command itself is handled.

## Dependencies
Depends on `RequestHandler.h`, protocol requests, and LLVM errors.

## Integration points
Works with `DAP::IsCancelled`, debugger interruption, progress cancellation expectations, and request response generation.

## Risks
DAP cancellation is best-effort. A request may already be running or complete before the cancel request is processed.

## Test/build signals
Tests should cover cancelling queued requests, cancelling active interruptible requests, and ensuring cancelled requests still send a response.
