# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/StepOutRequestHandler.cpp

## Purpose
This handler implements DAP `stepOut`, resuming the selected thread until it returns from the current function.

## Important APIs/Data Structures
- `StepOutRequestHandler::Run` consumes `StepOutArguments`.
- `dap.GetLLDBThread` maps the DAP thread ID to `lldb::SBThread`.
- `dap.focus_tid` records the resuming thread for later stopped-event focus.
- `lldb::SBThread::StepOut` performs the LLDB stepping operation.

## Control Flow
The handler rejects requests unless the process is stopped, then validates the requested thread. It stores the thread ID in `dap.focus_tid`, calls `StepOut`, and returns `ToError(error)`.

## Dependencies
The file depends on `DAP.h`, `LLDBUtils.h`, protocol request definitions, and LLDB thread/error APIs. `EventHelper.h` is included for the surrounding handler/event integration.

## Integration Points
The operation's completion is observed later by event handling that sends a DAP `stopped` event. The request's `singleThread` and granularity arguments are parsed by the protocol layer, but this file delegates to plain `SBThread::StepOut`.

## Risks
Because `singleThread` is not used here, client expectations for single-thread step-out rely on LLDB default behavior or other adapter layers. Invalid running/stopped state handling must stay consistent with other execution-control handlers.

## Test/Build Signals
Tests should cover successful step-out, invalid thread, running-process rejection, and focus-thread behavior in the subsequent stopped event. Build coverage requires protocol `StepOutArguments` and LLDB `SBThread::StepOut`.
