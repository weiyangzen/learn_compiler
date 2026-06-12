# Research: sources/gcc/libstdc++-v3/include/bits/std_mutex.h

## Purpose

This header provides core mutex primitives and lock tags for `<mutex>`. It wraps the platform threading abstraction layer (`gthr`) to define `std::mutex`, an internal condition-variable helper, timeout conversion support, and the fundamental RAII type `lock_guard`.

## Important APIs/data structures

- `__mutex_base` is the non-copyable internal base that owns a `__gthread_mutex_t` and handles static or dynamic initialization depending on platform support.
- `class mutex` exposes `lock`, `try_lock`, `unlock`, and `native_handle`, forwarding to `__gthread_mutex_*`.
- `class __condvar` is an internal helper used by higher-level condition-variable code; it wraps `__gthread_cond_t`, wait/notify operations, and optional `pthread_cond_clockwait`.
- `chrono::__to_timeout_gthread_time_t` converts a `chrono::time_point` to the thread backend’s timeout representation.
- Tag types `defer_lock_t`, `try_to_lock_t`, and `adopt_lock_t`, along with their inline constants, participate in the broader lock-management API family.
- `template<class _Mutex> class lock_guard` is the basic RAII ownership wrapper.

## Control flow

Initialization depends on whether the thread backend offers compile-time mutex and condvar initializers. When available, the members are default-initialized statically; otherwise constructors call backend init functions and destructors perform backend destruction.

At runtime:

1. `mutex::lock()` calls `__gthread_mutex_lock` and translates any nonzero error code into `std::__throw_system_error`.
2. `try_lock()` returns whether `__gthread_mutex_trylock` succeeded.
3. `unlock()` forwards to `__gthread_mutex_unlock`.
4. `lock_guard` acquires in its constructor unless `adopt_lock_t` is used, and always releases in its destructor.
5. `__condvar` waits and notifies directly through the gthread condition-variable API, asserting success for operations expected not to fail.

## Dependencies

- `<errno.h>` for codes such as `EBUSY`.
- `bits/chrono.h` for timeout conversion helpers.
- `bits/functexcept.h` for `__throw_system_error`.
- `bits/gthr.h` for the portable threading backend and native mutex/condvar types.

## Integration points

- This file is consumed by `<mutex>` and underpins higher-level types such as `unique_lock`, `scoped_lock`, `timed_mutex`, and `condition_variable` defined elsewhere.
- `native_handle()` exposes backend handles for platform-specific interop.
- `__condvar` and `chrono::__to_timeout_gthread_time_t` are internal support points for timed waiting logic implemented in adjacent headers.

## Risks

- The code is split between static-initializer and runtime-initializer configurations, so platform-specific regressions can hide in rarely tested branches.
- Error handling is asymmetric: `lock()` throws on error, while some `unlock()` and condition-variable paths assume success and rely on assertions instead.
- `__condvar` destruction asserts that no threads remain blocked; misuse higher in the stack can surface as debug-only failures.
- Correctness depends on the gthread abstraction accurately matching platform semantics, especially for timed waits and optional clock-based waiting.

## Test/build signals

- Build signal: `_GLIBCXX_HAS_GTHREADS` must be set appropriately for real threading support; otherwise dependent facilities may compile out or fail elsewhere.
- Behavioral signal: mutex lock/unlock, `try_lock`, RAII release, and condition-variable waits should be exercised under both contended and uncontended conditions.
- Platform signal: timed-wait paths need coverage on systems with and without `_GLIBCXX_USE_PTHREAD_COND_CLOCKWAIT`.
