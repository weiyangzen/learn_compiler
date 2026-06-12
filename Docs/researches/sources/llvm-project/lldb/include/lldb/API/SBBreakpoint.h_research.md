# Research: sources/llvm-project/lldb/include/lldb/API/SBBreakpoint.h

## Purpose
`SBBreakpoint` is the public handle for LLDB breakpoints, and `SBBreakpointList` is a target-scoped collection wrapper. They expose breakpoint identity, options, callbacks, locations, events, and serialization.

## Important APIs and Data Structures
`SBBreakpoint` includes ID/validity, target lookup, location lookup, enable/one-shot/internal/hardware state, hit and ignore counts, conditions, auto-continue, thread/queue filters, C and script callbacks, command lists, names, location counts, descriptions, event helpers, hardware conversion, scripted resolver locations, and `SerializeToStructuredData`. Storage is a weak breakpoint pointer. `SBBreakpointList` wraps a shared implementation and exposes list operations.

## Control Flow
Targets create breakpoints, clients configure options, LLDB resolves locations, process execution reports hits, and clients query events or hit counts. Script callbacks and command lists run when locations are hit.

## Dependencies
The header includes `SBDefines.h`, references many SB types, and friends `SBTarget`, `SBBreakpointLocation`, `SBBreakpointName`, scripting bridges, and private breakpoint types.

## Integration Points
Breakpoints integrate with targets, processes, events, command interpreter callbacks, Python scripting, and structured data serialization.

## Risks
Weak-pointer storage means a wrapper can become invalid after deletion. Callback APIs differ under SWIG. Hardware breakpoints can fail due to target resource limits. Scripted resolver location APIs are only valid in specific resolver contexts.

## Test/Build Signals
Tests should create, enable/disable, name, condition, serialize, and delete breakpoints; verify event helpers; and exercise locations and callbacks. Build signals include header compile and SWIG binding compatibility.
