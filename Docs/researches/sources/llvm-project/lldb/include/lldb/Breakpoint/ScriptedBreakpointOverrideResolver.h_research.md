# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/ScriptedBreakpointOverrideResolver.h

## Purpose
Declares a target-level breakpoint resolver override backed by a scripted breakpoint class. It lets a scripted resolver replace another resolver when its validation and override checks succeed.

## Important APIs/Data Structures
`ScriptedBreakpointResolverOverride` derives from `Target::BreakpointResolverOverride`. It stores structured script arguments and script class name. APIs include constructor, `CopyIntoNewTarget`, `CheckForOverride`, and `Validate`.

## Control Flow
Targets consult registered resolver overrides before finalizing a breakpoint resolver. This override validates the script configuration, checks whether the initial resolver should be replaced, and returns a scripted resolver when appropriate.

## Dependencies
Depends on `SymbolContext`, `Target`, `StructuredDataImpl`, `BreakpointResolverSP`, and LLVM error handling.

## Integration Points
Works with `BreakpointResolverScripted` and target breakpoint creation. `CopyIntoNewTarget` supports cloning override state when breakpoints or target defaults are transferred.

## Risks
Invalid script class names or argument data must be rejected early. Override checks run before the replacement resolver has an owning breakpoint, so code must avoid assuming full breakpoint context.

## Test/Build Signals
Scripted breakpoint override tests should cover validation failures, successful replacement, target copying, and interaction with original resolver types.
