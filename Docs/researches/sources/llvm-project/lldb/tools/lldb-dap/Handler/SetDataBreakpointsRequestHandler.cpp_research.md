# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/SetDataBreakpointsRequestHandler.cpp

## Purpose
Implements DAP `setDataBreakpoints` by replacing LLDB watchpoints.

## Important APIs/data structures
Uses `SetDataBreakpointsArguments`, `SetDataBreakpointsResponseBody`, protocol `Breakpoint`, `Watchpoint`, and target watchpoint deletion.

## Control flow
Deletes all existing watchpoints, constructs `Watchpoint` wrappers for every requested data breakpoint, installs only the last breakpoint for duplicate start addresses by iterating backward, then returns protocol breakpoint states in request order.

## Dependencies
Depends on `DAP`, `EventHelper`, protocol requests, request framework, `Watchpoint.h`, and standard `set`.

## Integration points
Consumes `dataId` values produced by `dataBreakpointInfo` and stopped-event watchpoint translation in `EventHelper`.

## Risks
All watchpoints are replaced on every call. Duplicate addresses are intentionally collapsed, which may surprise clients expecting multiple access modes at the same address.

## Test/build signals
Tests should cover empty request clearing, read/write/readWrite watchpoints, duplicate addresses, invalid data IDs, and stopped events for watchpoint hits.
