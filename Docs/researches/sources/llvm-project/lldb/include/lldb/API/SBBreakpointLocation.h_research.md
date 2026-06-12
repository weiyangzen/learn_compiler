# Research: sources/llvm-project/lldb/include/lldb/API/SBBreakpointLocation.h

## Purpose
`SBBreakpointLocation` is the public handle for one resolved or facade location within an `SBBreakpoint`. It exposes address, hit state, per-location options, callbacks, and the parent breakpoint.

## Important APIs and Data Structures
Methods include `GetID`, `GetAddress`, `GetLoadAddress`, enable state, hit count, ignore count, condition, auto-continue, callbacks, command lists, thread and queue filters, `IsResolved`, `GetDescription`, and `GetBreakpoint`. Storage is a weak `BreakpointLocationSP`.

## Control Flow
Clients usually obtain locations from `SBBreakpoint`, then override per-location options or inspect resolution/hit state. LLDB process execution updates hit counts and triggers callbacks on matching locations.

## Dependencies
The header includes `SBBreakpoint.h` and `SBDefines.h`, and references scripting bridges, `SBAddress`, `SBStringList`, `SBStructuredData`, and `SBStream`.

## Integration Points
Locations connect breakpoint definitions to concrete addresses in targets and processes. They also integrate with script callbacks and command execution.

## Risks
Per-location settings can override breakpoint-level expectations. Weak storage can become invalid after breakpoint removal. Callback APIs are partially hidden from SWIG, so bindings must preserve the public scripting alternatives.

## Test/Build Signals
Tests should resolve breakpoints to one and many locations, configure per-location conditions and commands, validate hit counts, and ensure invalid locations are safe. Header compile and bindings are build signals.
