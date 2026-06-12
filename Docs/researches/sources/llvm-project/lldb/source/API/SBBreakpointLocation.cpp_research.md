# Research: sources/llvm-project/lldb/source/API/SBBreakpointLocation.cpp

## Purpose
`SBBreakpointLocation.cpp` implements the public wrapper for a resolved or pending location within a breakpoint. It exposes address, load address, hit/ignore counts, per-location options, callbacks, thread filters, and parent breakpoint access.

## Important APIs/Data Structures
The class stores a weak `BreakpointLocationSP`. It uses `BreakpointLocation`, parent `Breakpoint`, `BreakpointOptions`, `StopCondition`, `ThreadSpec`, `SBBreakpointCallbackBaton`, and SB wrappers for address, breakpoint, stream, string list, error, and structured data.

## Control Flow
Accessors resolve the weak pointer and generally lock the location target's API mutex. Option setters update the location's local options rather than the parent breakpoint's global options. Script callback methods route through the parent breakpoint's target debugger and script interpreter.

## Dependencies
Dependencies include LLDB breakpoint internals, `Target`, `Debugger`, `ScriptInterpreter`, `SBBreakpointOptionCommon`, and public `SBAddress`, `SBBreakpoint`, `SBStringList`, `SBStructuredData`, and `SBStream`.

## Integration Points
Locations are created and returned by `SBBreakpoint` APIs and used by event helpers. They are the public point for per-address breakpoint behavior after resolver/filter processing.

## Risks
The object can become invalid when its parent breakpoint or target is removed. The one-argument `SetScriptCallbackFunction` only instruments and does not forward to the two-argument implementation, unlike `SBBreakpoint` and `SBBreakpointName`; this is an API behavior risk. Errors from `SetEnabled` are consumed.

## Test/Build Signals
Tests should cover validity after breakpoint deletion, per-location condition/thread/callback behavior, script callback overloads, command-line commands, resolved status, parent breakpoint retrieval, and description output.
