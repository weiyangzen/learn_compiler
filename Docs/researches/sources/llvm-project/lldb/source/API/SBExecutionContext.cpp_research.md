# Research: sources/llvm-project/lldb/source/API/SBExecutionContext.cpp

## Purpose
`SBExecutionContext.cpp` implements a public wrapper around LLDB execution context references. It packages target, process, thread, and frame context for APIs that need a specific debugging scope.

## Important APIs/Data Structures
The class owns an `ExecutionContextRef` in `m_exe_ctx_ref_sp`. Constructors accept another context, an existing private ref, `SBTarget`, `SBProcess`, `SBThread`, or `SBFrame`. APIs expose `GetTarget`, `GetProcess`, `GetThread`, `GetFrame`, private `get`, and assignment.

## Control Flow
Constructors seed the private context reference from the most specific supplied SB object. Getters lock or resolve the private context components and wrap them in their corresponding SB classes, returning invalid wrappers when absent.

## Dependencies
Dependencies include `ExecutionContextRef`, public `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, and instrumentation.

## Integration Points
`SBExecutionContext` is consumed by command interpreter command execution and command-file execution to override the default selected context.

## Risks
The context is a reference, so selected objects may disappear or change state. Thread/frame context can become stale after process resume. APIs that lock the context can interact with target/process synchronization.

## Test/Build Signals
Tests should cover construction from each SB object, getter consistency, invalid/default contexts, stale process/thread/frame behavior, and use as a command execution override.
