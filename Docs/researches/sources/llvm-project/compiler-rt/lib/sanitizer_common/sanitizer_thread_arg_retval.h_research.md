# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_thread_arg_retval.h

## Purpose
Declares `ThreadArgRetval`, a common sanitizer helper that tracks thread entry arguments and return values for leak detection and interceptor coordination.

## Important APIs and Data Structures
`ThreadArgRetval::Args` stores a thread routine pointer and an `arg_retval` field used first as the start argument and later as the return value. Public APIs include `Create`, `GetArgs`, `Finish`, `Detach`, `Join`, `GetAllPtrsLocked`, and lock helpers annotated for thread safety. Private `Data` adds a generation id, detached flag, and done flag. The map is `DenseMap<uptr, Data>`.

## Control Flow
`Create`, `Detach`, and `Join` are templated wrappers around platform operations so the table is updated only on successful thread API calls. `Create` holds the mutex while calling the create function to prevent a child from racing ahead without a recorded handle. `Join` records the generation before the real join without holding the lock, then erases afterward if the handle still matches.

## Dependencies
The header includes sanitizer common definitions, `sanitizer_dense_map.h`, `sanitizer_list.h`, and `sanitizer_mutex.h`. It uses thread-safety annotations via the mutex wrappers available in the sanitizer common headers.

## Integration Points
Thread interceptors instantiate the templated wrappers with platform-specific create, detach, and join functions. Leak-checking code locks the object and calls `GetAllPtrsLocked` to enumerate live roots.

## Risks
The class intentionally differs from `ThreadRegistry` by retaining exited joinable threads, so callers must not assume registry lifetime and arg/retval lifetime are identical. The FIXME comments document missing fork and cancellation support. Holding the lock across create is deliberate but requires create wrappers to avoid lock-order inversions.

## Test and Build Signals
Build signal is template instantiation in sanitizer thread interceptors. Runtime tests should exercise create failure, detached threads with no join, completed joinable threads before and after join, invalid joins, and leak root enumeration.
