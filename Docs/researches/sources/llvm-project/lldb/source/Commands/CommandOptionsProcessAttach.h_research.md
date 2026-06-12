# Research: sources/llvm-project/lldb/source/Commands/CommandOptionsProcessAttach.h

## Purpose
Declares the reusable option group for `process attach`.

## Important APIs/Data Structures
Defines `CommandOptionsProcessAttach`, derived from `OptionGroup`, with `SetOptionValue`, `OptionParsingStarting`, `GetDefinitions`, and public `ProcessAttachInfo attach_info`.

## Control Flow
Construction calls `OptionParsingStarting(nullptr)` so defaults are centralized. Each parse start clears `attach_info`, then the implementation fills it from parsed options.

## Dependencies
Includes `Options.h` for `OptionGroup` and `Process.h` for `ProcessAttachInfo`.

## Integration Points
Used by command objects that need process-attach option parsing. Its `GetDefinitions` implementation connects to the TableGen-generated `process attach` option table.

## Risks
Because `attach_info` is public mutable state, callers depend on the parse lifecycle clearing it before reuse. Adding a field to attach options requires synchronized changes in `Options.td`, the generated table, and `SetOptionValue`.

## Test/Build Signals
Compilation validates override signatures. Behavioral tests should verify repeated parses do not retain stale attach settings.
