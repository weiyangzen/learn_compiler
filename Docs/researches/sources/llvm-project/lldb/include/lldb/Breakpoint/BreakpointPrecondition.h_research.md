# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointPrecondition.h

## Purpose
Declares a polymorphic breakpoint-level precondition hook. It lets specialized breakpoints perform dynamic hit filtering without consuming the user-visible condition or callback slots.

## Important APIs/Data Structures
`BreakpointPrecondition` provides virtual `EvaluatePrecondition`, `ConfigurePrecondition`, and `GetDescription`. It is intentionally minimal and carries no data members in the base class.

## Control Flow
A `Breakpoint` can store a `BreakpointPreconditionSP`; during hit processing it evaluates the precondition before normal user filters and callbacks. Configuration and descriptions are delegated to derived precondition implementations.

## Dependencies
Depends on LLDB description-level enumerations and forward declarations for `Args`, `Status`, `StoppointCallbackContext`, and `Stream`.

## Integration Points
Used by `Breakpoint::SetPrecondition`, `EvaluatePrecondition`, and specialized breakpoint implementations such as exception-style breakpoints that need internal filtering.

## Risks
Derived preconditions must not resume the target and must preserve the user's own condition/callback semantics. A default implementation that always allows stopping must be clearly understood by callers.

## Test/Build Signals
Specialized breakpoint tests should verify precondition filtering, configuration errors, and description output. Build signals come from any plugin deriving from this interface.
