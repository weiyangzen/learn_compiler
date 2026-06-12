# Research: sources/llvm-project/lldb/source/Breakpoint/StoppointCallbackContext.cpp

## Purpose
This file implements the callback context passed to breakpoint and watchpoint stop callbacks. It bundles the triggering event, execution context, and whether the callback is being run synchronously.

## Important APIs/Data Structures
`StoppointCallbackContext` contains `event`, `exe_ctx_ref`, and `is_synchronous`. Its constructor accepts an `Event *`, `ExecutionContext`, and boolean synchronous flag.

## Control Flow
The default constructor leaves default state from the class declaration. The argument constructor stores the event pointer, copies the execution context into `exe_ctx_ref`, and records synchronous mode. `Clear` resets the event to null, clears the execution context reference, and sets synchronous mode false.

## Dependencies
It depends on `StoppointCallbackContext.h`, which provides access to `Event` and `ExecutionContext` declarations.

## Integration Points
Breakpoint and watchpoint callback dispatch uses this context to decide whether callbacks should run, to access target/process/thread/frame state, and to compare execution contexts, as in variable watchpoint disabler logic.

## Risks
The event pointer is non-owning, so lifetime must be controlled by the caller. Callback behavior may change based on `is_synchronous`; mismatched synchronous flags can cause `WatchpointOptions::InvokeCallback` to skip user callbacks. Clearing the execution context invalidates later target/process lookups.

## Test/Build Signals
It is part of `lldbBreakpoint`. Indirect tests include breakpoint command callbacks, watchpoint callbacks, and code paths that clear and reuse callback contexts.
