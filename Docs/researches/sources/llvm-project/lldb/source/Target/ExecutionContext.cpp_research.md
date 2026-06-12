# Research: sources/llvm-project/lldb/source/Target/ExecutionContext.cpp

## Purpose
Implements strong and weak references to the current LLDB execution scope: target, process, thread, and stack frame. It also provides a guarded stopped-process context for APIs that require process quiescence.

## Important APIs/data structures
`ExecutionContext` stores shared pointers. `ExecutionContextRef` stores weak pointers plus thread ID, stack ID, and optional scripted-frame-provider list identity. `StoppedExecutionContext` owns an API mutex lock and process run-lock locker until `AllowResume`.

## Control flow
Constructors and `SetContext` methods fill broader scopes from narrower ones, for example frame to thread to process to target. `GetStoppedExecutionContext` locks the target API mutex, obtains the process run lock, verifies the process is stopped, and returns an error if frame-provider state disappeared. `ExecutionContextRef` can adopt selected process/thread/frame only while the process run lock indicates a stopped state. `GetFrameSP` first consults remembered frame-list identity before falling back to thread lookup.

## Dependencies
Uses `Target`, `Process`, `Thread`, `StackFrame`, `ExecutionContextScope`, process run locks, state helpers, and LLDB logging.

## Integration points
Used broadly by command handling, expression evaluation, value objects, breakpoints, stop handling, and APIs that persist context without extending object lifetimes.

## Risks
Returning stale thread/frame pointers is mitigated but not impossible if process state changes concurrently. `GetTargetRef` and similar methods assert rather than report errors. Scripted frame provider disappearance is an explicit error path.

## Test/build signals
Signals include API-lock/run-lock tests, selected-frame adoption tests, expression and command context tests, and scripted-frame-provider lifetime tests.
