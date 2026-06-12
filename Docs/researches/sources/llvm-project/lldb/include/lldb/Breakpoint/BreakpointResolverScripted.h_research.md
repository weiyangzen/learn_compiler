# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointResolverScripted.h

## Purpose
Declares the resolver that delegates breakpoint resolution and hit behavior to a scripted breakpoint implementation.

## Important APIs/Data Structures
`BreakpointResolverScripted` derives from `BreakpointResolver` and stores script class name, search depth, structured arguments, error state, scripted-breakpoint interface pointer, and a flag recording whether the breakpoint was sent to the script. APIs include constructor, structured-data creation/serialization, `SearchCallback`, `GetDepth`, `GetDescription`, scripted `WasHit`, location description lookup, `OverridesResolver`, `NotifyBreakpointSet`, `CopyForBreakpoint`, and lazy implementation creation.

## Control Flow
On first use or breakpoint assignment, the resolver creates a script-side implementation through the script interpreter. Search callbacks are delegated to that implementation, which may create facade locations or report dynamic hit locations. `WasHit` lets the script remap a physical hit to a facade location.

## Dependencies
Depends on `BreakpointResolver`, `ModuleSpec`, `StructuredDataImpl`, `ScriptedBreakpointInterface`, `ScriptInterpreter`, `Target`, and stack-frame/breakpoint-location pointers.

## Integration Points
Used by scripted breakpoint commands/APIs and by resolver override mechanisms. It integrates with `Breakpoint` facade locations and the debugger's script interpreter.

## Risks
Script errors must be captured without destabilizing normal breakpoint handling. Lazy creation depends on target/debugger script interpreter availability. Facade locations and override behavior can confuse user-visible location counts if not synchronized.

## Test/Build Signals
Scripted breakpoint tests should cover resolution, hit remapping, location descriptions, override behavior, serialization, and script error reporting.
