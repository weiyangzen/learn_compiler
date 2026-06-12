# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/StepInRequestHandler.cpp

## Purpose
This handler implements DAP `stepIn`, resuming a selected thread either by instruction stepping or by LLDB source-level step-in, optionally targeting a previously discovered call target.

## Important APIs/Data Structures
- `StepInRequestHandler::Run` consumes `StepInArguments` and returns `llvm::Error`.
- `dap.GetLLDBThread` resolves the DAP thread ID.
- `dap.step_in_targets` maps DAP step-in target IDs to function names from `stepInTargets`.
- `lldb::SBThread::StepInstruction` and `SBThread::StepInto` perform execution control.
- `ToError` converts `SBError` to adapter error form.

## Control Flow
The handler requires the process to be stopped, resolves the thread, and stores the LLDB thread ID in `dap.focus_tid` for later stopped-event focus. Instruction granularity calls `StepInstruction(false)`. Otherwise it looks up the optional `targetId` in the step-in target cache, computes the run mode from `singleThread`, calls `StepInto`, and converts the LLDB error.

## Dependencies
The file depends on `DAP.h`, `EventHelper.h`, `LLDBUtils.h`, protocol requests/types, and LLDB thread/run-mode APIs.

## Integration Points
It consumes data populated by `StepInTargetsRequestHandler` and influences later stopped events through `dap.focus_tid`. Its behavior is exposed only when the adapter advertises stepping granularity and step-in capabilities.

## Risks
The cached step-in target ID is an instruction address, so stale cache entries after resume or source changes could select a wrong or unavailable function. `singleThread` maps to LLDB run modes only for source-level stepping; instruction stepping does not explicitly pass a run mode in this file. Invalid thread and running-process states are surfaced as DAP errors.

## Test/Build Signals
Tests should cover instruction stepping, normal step-in, target-specific step-in after `stepInTargets`, invalid thread IDs, and `singleThread` behavior. Build signals require protocol stepping enum support and LLDB thread stepping APIs.
