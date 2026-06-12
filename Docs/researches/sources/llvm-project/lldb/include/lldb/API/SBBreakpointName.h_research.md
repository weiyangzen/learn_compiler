# Research: sources/llvm-project/lldb/include/lldb/API/SBBreakpointName.h

## Purpose
`SBBreakpointName` exposes named breakpoint option presets. It lets clients define reusable breakpoint settings and policy controls by name.

## Important APIs and Data Structures
Constructors bind a name to a target or breakpoint. Methods cover validity, name access, enable/one-shot/ignore/condition/auto-continue settings, thread and queue filters, callbacks, command lists, script body, help string, allow-list/delete/disable policy flags, and descriptions. Storage is `std::unique_ptr<SBBreakpointNameImpl>`.

## Control Flow
Clients construct or retrieve a named breakpoint configuration, mutate its options, and LLDB applies those options to breakpoints using the name. `UpdateName` transfers wrapper state to the private breakpoint-name object.

## Dependencies
The header includes `SBDefines.h` and references target, breakpoint, stream, error, structured data, and string list types. It depends on private `BreakpointName`.

## Integration Points
It integrates with `SBTarget` and `SBBreakpoint` naming APIs, command callbacks, script callbacks, and UI policy for listing/deleting/disabling named breakpoints.

## Risks
Named settings can affect multiple breakpoints, so accidental mutation has broad effects. Policy flags need consistent enforcement by command/API layers. Callback lifetime and script error handling matter.

## Test/Build Signals
Tests should create names from targets and breakpoints, apply conditions/commands/policies, check descriptions, and verify option propagation. Header compile and binding generation are signals.
