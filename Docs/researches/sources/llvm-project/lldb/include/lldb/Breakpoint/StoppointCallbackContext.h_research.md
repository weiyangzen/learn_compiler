# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/StoppointCallbackContext.h

## Purpose
Declares the context object passed to breakpoint/watchpoint callbacks and stop-condition evaluation. It packages the stop event, execution context, and synchronous/asynchronous callback phase.

## Important APIs/Data Structures
`StoppointCallbackContext` contains `Event *event`, `ExecutionContextRef exe_ctx_ref`, and `bool is_synchronous`. It provides default and event/context constructors plus `Clear`.

## Control Flow
When a stop point is hit, stop handling constructs this context and passes it through `ShouldStop`, condition evaluation, and callback invocation. Callbacks may inspect or modify the event to influence reported stop meaning.

## Dependencies
Depends on `ExecutionContext`, `ExecutionContextRef`, `Event`, and LLDB private callback declarations.

## Integration Points
Used by `BreakpointOptions`, `BreakpointLocation`, `BreakpointSite`, `WatchpointOptions`, `Watchpoint`, `WatchpointResource`, and preconditions.

## Risks
The raw event pointer is non-owning and mutable, so lifetime and mutation discipline are required. Synchronous callbacks must avoid operations that resume or otherwise conflict with private stop handling.

## Test/Build Signals
Callback tests, condition tests, synchronous/asynchronous breakpoint command tests, and watchpoint callback tests exercise this context.
