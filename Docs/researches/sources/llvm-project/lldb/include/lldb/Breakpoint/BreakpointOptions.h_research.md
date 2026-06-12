# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointOptions.h

## Purpose
Declares the option bundle used by breakpoints, breakpoint locations, and breakpoint names. It centralizes callbacks, command callbacks, enabled state, one-shot/auto-continue behavior, ignore count, thread filters, and stop conditions.

## Important APIs/Data Structures
`OptionKind` bit flags record which options are set at a given level. `CommandData` serializes breakpoint command callbacks, and `CommandBaton` carries them as a typed baton. Core APIs include constructors, serialization, assignment/copy-over-set-options, callback setup/clearing/invocation, condition setters/getters, enable/one-shot/auto-continue/ignore controls, thread spec access, descriptions, `SetCommandDataCallback`, `Clear`, and `AnySet`.

## Control Flow
Breakpoint-level options are usually fully set; name/location options may only set selected flags. Hit processing asks the relevant option set whether a callback should run at the current synchronous/asynchronous phase, then evaluates conditions and callback return values to determine stop behavior.

## Dependencies
Depends on `StopCondition`, `Baton`, `Flags`, `StringList`, `StructuredData`, `ThreadSpec`, `Target`, `Status`, and callback typedefs from LLDB private headers.

## Integration Points
Owned by `Breakpoint`, optional inside `BreakpointLocation`, and embedded in `BreakpointName`. Serialization supports breakpoint persistence, while command callback data bridges command interpreter/script execution.

## Risks
Synchronous callbacks have restrictions and bypass some normal stop logic if misused. Set-flag semantics are critical for option inheritance; copying all fields instead of set fields can change user-visible behavior.

## Test/Build Signals
Conditional breakpoint, command callback, one-shot, auto-continue, ignore-count, thread-specific, and serialized-breakpoint tests are the key signals.
