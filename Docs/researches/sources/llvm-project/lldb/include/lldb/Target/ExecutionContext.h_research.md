# Research: sources/llvm-project/lldb/include/lldb/Target/ExecutionContext.h

## Purpose
`ExecutionContext.h` defines LLDB's baton objects for passing target, process, thread, and frame context through debugger APIs. It distinguishes long-lived weak references from short-lived strong references and adds a locked stopped-process context for safe resume-sensitive operations.

## Important APIs/Data Structures
`ExecutionContextRef` stores weak target/process/thread/frame references plus thread id, stack id, and optional scripted frame provider descriptor. It provides setters from shared pointers and raw pointers, `Lock`, `HasThreadRef`, `HasFrameRef`, and clearing methods.

`ExecutionContext` stores strong `TargetSP`, `ProcessSP`, `ThreadSP`, and `StackFrameSP` references. It provides many constructors, pointer/reference/shared-pointer accessors, `SetContext` overloads, scope checks, register context lookup, address byte size, byte order, and best-scope selection.

`StoppedExecutionContext` extends `ExecutionContext` with an API mutex lock and `ProcessRunLock::ProcessRunLocker`. `GetStoppedExecutionContext` returns an `llvm::Expected<StoppedExecutionContext>`.

## Control Flow
Long-lived users store `ExecutionContextRef`. When work begins, `Lock` converts surviving weak references into an `ExecutionContext`. Scope setters cascade from frame to thread, process, and target. Stopped context creation locks process/API state and only releases resume permission through destruction or `AllowResume`.

## Dependencies
The header depends on `<mutex>`, `ProcessRunLock`, `StackID`, `SyntheticFrameProvider`, and LLDB private declarations.

## Integration Points
Execution contexts are passed through expression evaluation, variable inspection, breakpoint callbacks, command execution, frame formatting, and runtime/plugin APIs. `ExecutionContextScope` constructors bridge context-producing objects into this representation.

## Risks
Using `ExecutionContext` for long-term storage can unintentionally keep debug objects alive. Weak references may expire or refer to changed backing objects, so lock results must be checked. Stopped contexts require careful ownership of locks to avoid resuming while callers still assume stopped state.

## Test/Build Signals
Tests should cover context construction from target/process/thread/frame, weak-to-strong locking after object invalidation, scope predicates, selected frame adoption, scripted frame identifiers, and `StoppedExecutionContext::AllowResume`.
