# Research: sources/llvm-project/lldb/tools/lldb-dap/FunctionBreakpoint.cpp

## Purpose
Implements DAP function breakpoints as LLDB name breakpoints.

## Important APIs/data structures
The constructor copies the DAP function name and initializes the base `Breakpoint` with condition and hit condition. `SetBreakpoint` creates an LLDB breakpoint by function name and then applies base breakpoint configuration.

## Control flow
Empty function names are ignored. Non-empty names are installed under the DAP API mutex.

## Dependencies
Depends on `FunctionBreakpoint.h`, `DAP`, LLDB mutex/target breakpoint APIs, and the base `Breakpoint` wrapper.

## Integration points
Used by `SetFunctionBreakpointsRequestHandler` and stored in `DAP::function_breakpoints` keyed by function name.

## Risks
Name-based breakpoints can resolve to multiple symbols or no symbol depending on target/debug info. Empty names silently skip installation.

## Test/build signals
Tests should verify insertion, update, removal, condition/hit-condition propagation, and unresolved function breakpoint reporting.
