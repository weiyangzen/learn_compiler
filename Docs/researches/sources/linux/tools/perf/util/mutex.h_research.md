# Research: sources/linux/tools/perf/util/mutex.h

## Purpose
`mutex.h` declares perf's pthread wrapper types and optional compiler thread-safety annotations. It gives perf code a stable lock API while allowing Clang/GCC attributes to document locking contracts when available.

## Important APIs/data structures
The header defines annotation macros such as `GUARDED_BY`, `PT_GUARDED_BY`, `LOCKABLE`, `LOCKS_EXCLUDED`, `EXCLUSIVE_LOCK_FUNCTION`, `UNLOCK_FUNCTION`, and `EXCLUSIVE_LOCKS_REQUIRED`. Unsupported compilers get empty definitions. `struct mutex` wraps `pthread_mutex_t`; `struct cond` wraps `pthread_cond_t`. The exported API covers default, process-shared, and recursive mutex initialization; locking; trylocking; destruction; condition initialization; wait; signal; and broadcast.

## Control flow
Callers initialize a `struct mutex` or `struct cond`, use the wrapper operations, and destroy it. Annotation macros describe expected lock state for static analysis but do not affect runtime behavior when attributes are unavailable.

## Dependencies
The header depends on `<pthread.h>` and `<stdbool.h>`. The attribute feature detection uses `__has_attribute` where present.

## Integration points
Shared utility code can include this header to express lock ownership in structure fields and function signatures. The C implementation maps these declarations to pthread calls.

## Risks
The annotations are conditional; builds without full attribute support get no static checking. The wrapper exposes the pthread object as a public field, so external code can bypass the abstraction and weaken invariants.

## Test/build signals
Builds with Clang thread-safety attributes provide the strongest compile-time signal. Runtime validation comes from threaded perf command tests and process-shared lock scenarios.
