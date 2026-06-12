# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/SetFunctionBreakpointsRequestHandler.cpp

## Purpose
Handles DAP `setFunctionBreakpoints` by replacing the set of function-name breakpoints.

## Important APIs/data structures
Uses `SetFunctionBreakpointsArguments`, `SetFunctionBreakpointsResponseBody`, `FunctionBreakpoint`, `DAP::function_breakpoints`, and protocol breakpoints.

## Control flow
Builds a set of existing names, creates or updates each requested function breakpoint, returns each breakpoint's protocol state, then deletes and erases breakpoints whose names were not seen in the new request.

## Dependencies
Depends on `DAP`, `EventHelper`, and request framework.

## Integration points
Uses `FunctionBreakpoint` wrapper and DAP target breakpoint deletion. Breakpoint events later report resolution changes.

## Risks
Function name is the identity key, so duplicate request entries with the same name collapse into one stored breakpoint. Removing breakpoints depends on name tracking staying consistent.

## Test/build signals
Tests should cover create, update, remove, duplicate names, conditions/hit conditions, unresolved functions, and breakpoint event changes.
