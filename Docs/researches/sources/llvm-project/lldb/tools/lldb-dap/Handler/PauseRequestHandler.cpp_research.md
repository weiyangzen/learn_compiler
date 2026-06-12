# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/PauseRequestHandler.cpp

## Purpose
Handles DAP `pause` by stopping the debuggee process.

## Important APIs/data structures
Uses `PauseArguments`, `SBProcess`, `SBError`, and `LLDBUtils::ToError`.

## Control flow
Gets the current target process, calls `process.Stop()`, and returns any LLDB error. The stopped event is emitted asynchronously by the event thread after LLDB reports the state change.

## Dependencies
Depends on `DAP`, `EventHelper`, `LLDBUtils`, protocol requests, and request framework.

## Integration points
Pairs with process-state handling in `EventHelper`, which sends the DAP stopped event with pause semantics.

## Risks
The handler does not use `args.threadId`; it stops the whole process. Stop may fail if no valid process is running.

## Test/build signals
Tests should cover pause while running, pause with no process, pause while already stopped, and subsequent stopped-event emission.
