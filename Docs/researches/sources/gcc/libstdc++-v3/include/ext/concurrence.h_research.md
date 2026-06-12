# Research: sources/gcc/libstdc++-v3/include/ext/concurrence.h

## Purpose
This header provides lightweight concurrency abstractions used by GNU extension allocators and legacy libstdc++ internals: lock-policy selection, mutex wrappers, condition variables, and associated exception types.

## Important APIs/Data Structures
- `_Lock_policy` and `__default_lock_policy`: compile-time selection between `_S_single`, `_S_mutex`, and `_S_atomic`.
- Exception types: `__concurrence_lock_error`, `__concurrence_unlock_error`, `__concurrence_broadcast_error`, `__concurrence_wait_error`.
- `__mutex` and `__recursive_mutex`: gthread-backed mutex wrappers.
- `__scoped_lock`: RAII lock guard for `__mutex`.
- `__cond`: condition variable wrapper, only when `__GTHREAD_HAS_COND` is available.

## Control Flow
- `__default_lock_policy` is chosen at compile time based on whether threads are supported and whether the build prefers atomic locking.
- Mutex constructors initialize gthread primitives only when needed; in non-threaded or inactive-thread builds the wrapper becomes mostly inert.
- `lock()` and `unlock()` call the gthread mutex APIs and throw the corresponding error wrappers on failure.
- `__scoped_lock` acquires in its constructor and releases in its destructor.
- `__cond::broadcast()`, `wait()`, and `wait_recursive()` delegate to gthread condition APIs and throw on failure.

## Dependencies
- `<bits/gthr.h>` for the threading backend.
- `<exception>`, `<bits/exception_defines.h>`, and type-trait helpers.
- Libstdc++ exception/abort macros via `_GLIBCXX_THROW_OR_ABORT`.

## Integration Points
- Used directly by extension allocators such as `bitmap_allocator` and indirectly by threading-aware memory pool code.
- Supplies a stable internal abstraction so allocator code does not manipulate gthread primitives directly.

## Risks
- The wrappers are intentionally thin; callers still need correct lock ordering and wait/broadcast discipline.
- Behavior differs depending on whether `__gthread_active_p()` reports active threading, which can make code paths vary by runtime environment.
- Only `__scoped_lock` for `__mutex` is provided here; users of recursive mutexes manage them manually.

## Test/Build Signals
- Build behavior depends on `__GTHREADS` and `__GTHREAD_HAS_COND`.
- In no-thread configurations these wrappers compile but largely no-op, so both threaded and non-threaded builds are relevant.
- Exception paths are the main runtime signal for backend failures, especially in debug or fault-injection testing.
