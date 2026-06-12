# Research: sources/llvm-project/lld/Common/CommonLinkerContext.cpp

## Purpose
This file manages the process-global pointer to the active `CommonLinkerContext`. It provides lifecycle hooks for lld invocations, initializes LLVM codegen command flag registration, destroys per-context specific allocators, and exposes helpers to query or destroy the current context.

## Important APIs/Data Structures
The key state is static `CommonLinkerContext *lctx`. The constructor assigns `lctx` and constructs `codegen::RegisterCodeGenFlags` to trigger static codegen flag initialization. The destructor explicitly destroys objects held in `instances`, then clears `lctx`. Public helpers are `commonContext`, `hasContext`, and `CommonLinkerContext::destroy`.

## Control Flow
An lld driver creates a concrete context before doing work. Shared utilities call `context()` or `commonContext()` to access allocators, diagnostics, and other shared state. At shutdown, `destroy` deletes the current context if present; destructor cleanup handles placement-new allocator instances before clearing the global pointer.

## Dependencies
The file depends on the common context and error/memory headers, plus LLVM codegen command flags. It assumes only one active context at a time in this global-state implementation.

## Integration Points
`DriverDispatcher.cpp` destroys the context after driver execution. `Memory.cpp` uses `context().instances` and `context().bAlloc`. `ErrorHandler.cpp` accesses `context().e`. The comments note this as transitional global state until context is passed or made thread-local.

## Risks
Concurrent lld invocations in one process are unsafe with this single global pointer. Accessing `commonContext` without an active context asserts. Manual destructor calls for allocator instances require correct registration and trivial cleanup assumptions.

## Test/Build Signals
Library-use tests should call `lldMain` repeatedly and verify `canRunAgain` behavior. Crash-recovery tests should ensure `destroy` is safe when no context exists. Build signals include successful linkage with LLVM codegen command flag registration.
