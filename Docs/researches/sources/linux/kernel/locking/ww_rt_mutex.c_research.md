# Research: sources/linux/kernel/locking/ww_rt_mutex.c

## Purpose
This file provides the RT mutex-backed implementation of the public ww mutex API. It adapts wound/wait mutex semantics to `rt_mutex` while preserving lockdep nesting, priority inheritance behavior, and the shared helper logic from `ww_mutex.h`.

## Important APIs/Data Structures
Exported APIs are `ww_mutex_trylock()`, `ww_mutex_lock()`, `ww_mutex_lock_interruptible()`, and `ww_mutex_unlock()`. The internal implementation wraps `struct ww_mutex`, its `base` `struct rt_mutex`, and `struct ww_acquire_ctx`. It includes `rtmutex.c` with `RT_MUTEX_BUILD_MUTEX` and `WW_RT` to build the required RT primitives and select the RT branches in `ww_mutex.h`.

## Control Flow
`ww_mutex_trylock()` falls back to plain `rt_mutex_trylock()` for context-less callers. With a context, it clears `wounded` when no locks are held, tries `__rt_mutex_trylock()`, publishes ww context via `ww_mutex_set_context_fastpath()`, and records lockdep nesting. `__ww_rt_mutex_lock()` handles common blocking acquisition, rejects recursive same-context acquisition with `-EALREADY`, tries the fast RT acquisition path, and otherwise calls `rt_mutex_slowlock()` with the ww context and task state. Unlock clears ww context bookkeeping, releases lockdep state, and calls `__rt_mutex_unlock()`.

## Dependencies
The file depends on `rtmutex.c`, `linux/spinlock.h`, lockdep, scheduler sleepability, and shared ww helpers. Interruptible locking depends on `TASK_INTERRUPTIBLE`; normal locking uses `TASK_UNINTERRUPTIBLE`.

## Integration Points
This is the implementation used when ww mutexes are built on RT mutexes, especially for PREEMPT_RT-style configurations. It exports the same symbols expected by ww mutex users and is validated by shared ww mutex selftests.

## Risks
The code must keep ww context state and RT mutex ownership synchronized. Returning without `mutex_release()` on failed slowlock would leak lockdep state, so the error cleanup is important. Priority inheritance and wound/wait ordering interact through the RT waiter tree selected in `ww_mutex.h`.

## Test/Build Signals
Build signals include successful compilation of `rtmutex.c` under `RT_MUTEX_BUILD_MUTEX` and exported ww symbols. Runtime signals are selftest success from `test-ww_mutex.c`, especially ABBA and cycle recovery under RT waiter ordering.
