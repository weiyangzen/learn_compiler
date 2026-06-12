# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/NextRequestHandler.cpp

## Purpose
Handles DAP `next` step-over requests.

## Important APIs/data structures
Uses `NextArguments`, stepping granularity, `SBThread`, `SBError`, `RunMode`, and DAP `focus_tid`.

## Control flow
Requires a stopped process, resolves the target thread, records focus thread, then performs instruction step-over or source-level `StepOver` using single-thread or during-stepping mode.

## Dependencies
Depends on `DAP`, `EventHelper`, `LLDBUtils`, protocol types, request framework, LLVM errors, and LLDB thread APIs.

## Integration points
The event thread later reports the resulting stopped event, and focus tracking affects UI focus.

## Risks
Invalid thread IDs fail. Single-thread semantics depend on LLDB backend support.

## Test/build signals
Tests should cover not-stopped, invalid thread, instruction granularity, source granularity, single-thread mode, and focus thread updates.
