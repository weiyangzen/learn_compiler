# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_thread_arg_retval.cpp

## Purpose
Implements storage of thread start arguments and return values for leak checking and interceptor wrappers. It keeps pointers alive until detach or join semantics say they can be discarded.

## Important APIs and Data Structures
Defines `ThreadArgRetval::CreateLocked`, `GetArgs`, `Finish`, `BeforeJoin`, `AfterJoin`, `DetachLocked`, and `GetAllPtrsLocked`. The backing `DenseMap<uptr, Data>` maps a thread handle to `Args`, generation id, detached state, and done state.

## Control Flow
Creation installs a fresh `Data` record and advances a generation counter, avoiding the reserved invalid value. `GetArgs` returns the routine and original argument unless the thread is done. `Finish` removes detached threads immediately or stores the return value for joinable threads. `Join` is split into `BeforeJoin`, which snapshots the generation without holding the lock across the real join, and `AfterJoin`, which erases only if the handle still refers to the same generation. `DetachLocked` erases already-finished threads or marks running threads detached.

## Dependencies
The implementation depends on `sanitizer_thread_arg_retval.h`, placement-new support indirectly through sanitizer containers, `DenseMap`, mutex locking, common flags, `Report`, and `Die`.

## Integration Points
Pthread or platform thread interceptors use the templated wrappers declared in the header, while leak checkers call `GetAllPtrsLocked` to treat current arguments and return values as roots. Invalid join detection is controlled by `common_flags()->detect_invalid_join`.

## Risks
Thread cancellation is explicitly unsupported and can keep pointers alive forever. Fork support is also missing. Invalid join handling can terminate the process when the flag is enabled. Correctness depends on interceptors calling create, finish, detach, and join hooks in the right order with stable thread ids.

## Test and Build Signals
Tests should cover joinable thread return values as leak roots until join, detached thread cleanup, invalid join diagnostics, thread id reuse protected by generation ids, and no deadlock around joins. Build coverage comes from sanitizer runtimes that enable thread interceptors and leak checking.
