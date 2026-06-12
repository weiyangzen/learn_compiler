# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/SetBreakpointsRequestHandler.cpp

## Purpose
Handles DAP `setBreakpoints` for source breakpoints.

## Important APIs/data structures
Uses `SetBreakpointsArguments`, `SetBreakpointsResponseBody`, protocol `Breakpoint`, and `DAP::SetSourceBreakpoints`.

## Control flow
Delegates all source breakpoint replacement and installation logic to `DAP::SetSourceBreakpoints`, then returns the resulting protocol breakpoints.

## Dependencies
Depends on `DAP`, protocol requests, and request framework.

## Integration points
Works with DAP source-breakpoint maps and breakpoint change events in `EventHelper`.

## Risks
The handler is thin, so correctness depends on `DAP::SetSourceBreakpoints`; source mapping and replacement semantics must be handled there.

## Test/build signals
Tests should cover replacing breakpoints for one source, clearing all breakpoints, conditions, hit conditions, source references, and breakpoint event updates.
