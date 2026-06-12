# Research: sources/llvm-project/lldb/tools/lldb-dap/ExceptionBreakpoint.cpp

## Purpose
Implements exception breakpoint installation and clearing.

## Important APIs/data structures
`ExceptionBreakpoint::SetBreakpoint` creates an LLDB exception breakpoint for a language and catch/throw kind, labels it with the DAP breakpoint marker, applies a condition, and returns a protocol breakpoint. `ClearBreakpoint` deletes it from the target.

## Control flow
Set is lazy: if `m_bp` is invalid it creates the LLDB breakpoint, otherwise it updates the condition. Clear is a no-op for invalid breakpoints.

## Dependencies
Depends on `DAP`, `BreakpointBase`, protocol breakpoint type, LLDB target/breakpoint/mutex APIs, and standard locking.

## Integration points
Used by `SetExceptionBreakpointsRequestHandler`, DAP exception breakpoint lookup, and stopped-event translation.

## Risks
The condition is passed via `condition.data()`, so callers must provide string storage that remains valid for the call. Missing DAP labels would break breakpoint-event classification.

## Test/build signals
Tests should verify catch/throw filters install once, update conditions, clear unset filters, and report exception stop reasons.
