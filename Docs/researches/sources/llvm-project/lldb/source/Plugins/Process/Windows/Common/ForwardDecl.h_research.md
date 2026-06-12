# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/ForwardDecl.h

## Purpose
`ForwardDecl.h` centralizes forward declarations and shared pointer aliases for the Windows process plugin's common debug-driver types. It also defines the exception-disposition enum returned from debug delegates.

## Important APIs/data structures
- `ExceptionResult` has three states: `BreakInDebugger`, `MaskException`, and `SendToApplication`.
- Forward declarations cover `ProcessWindows`, `IDebugDelegate`, `DebuggerThread`, and `ExceptionRecord`.
- Aliases include `DebugDelegateSP`, `DebuggerThreadSP`, `ExceptionRecordSP`, and `ExceptionRecordUP`.

## Control flow
The enum directly controls `DebuggerThread` continuation behavior. `MaskException` maps to `DBG_CONTINUE`, `SendToApplication` maps to `DBG_EXCEPTION_NOT_HANDLED`, and `BreakInDebugger` keeps the debug loop blocked until another result is provided.

## Dependencies
Only `<memory>` is included, keeping this header lightweight and suitable for common use by headers that cannot include full definitions.

## Integration points
`IDebugDelegate`, `DebuggerThread`, `ProcessDebugger`, `LocalDebugDelegate`, and `NativeProcessWindows` all depend on these aliases and enum values to communicate exception handling results without circular includes.

## Risks
Because `ExceptionResult` lives outside the `lldb_private` namespace, changes to its names or placement can affect all including files. Any new enum value would need synchronized handling in `DebuggerThread::DebugLoop` and all delegate implementations.

## Test/build signals
Build failures in Windows process plugin headers would catch namespace or alias changes. Runtime tests for initial loader breakpoint, user breakpoints, first-chance exceptions, and second-chance exceptions validate the enum semantics.
