# Research: sources/linux/include/linux/ww_mutex.h

## Purpose
This header declares the kernel wound/wait mutex API, a deadlock-avoidance locking scheme for code that must acquire multiple locks from the same class in arbitrary order. It supports both wound/wait and wait/die policies and abstracts the underlying lock primitive between regular mutexes and RT mutexes depending on `CONFIG_PREEMPT_RT`.

## Important APIs/Data Structures
`struct ww_class` identifies a lock class, owns the monotonically increasing acquire stamp, lockdep keys, debug names, and the `is_wait_die` policy selector. `struct ww_mutex` wraps either `struct mutex` or `struct rt_mutex` as `base`, stores the owning `struct ww_acquire_ctx *ctx`, and records the class under debug builds. `struct ww_acquire_ctx` tracks the acquiring task, stamp, number of acquired locks, wounded state, policy, lockdep maps, and optional slowpath deadlock injection counters. Public macros include `DEFINE_WD_CLASS()`, `DEFINE_WW_CLASS()`, and the internal initializer `__WW_CLASS_INITIALIZER()`. Public functions include `ww_mutex_init()`, `ww_acquire_init()`, `ww_acquire_done()`, `ww_acquire_fini()`, `ww_mutex_lock()`, `ww_mutex_lock_interruptible()`, `ww_mutex_lock_slow()`, `ww_mutex_lock_slow_interruptible()`, `ww_mutex_unlock()`, `ww_mutex_trylock()`, `ww_mutex_destroy()`, and `ww_mutex_is_locked()`.

## Control Flow
Users create one `ww_class`, initialize each `ww_mutex` against that class, then initialize a stack `ww_acquire_ctx` before trying to lock a set of objects. Normal acquisition calls `ww_mutex_lock()` or `ww_mutex_lock_interruptible()` with the context; success increments the transaction state, `-EALREADY` reports that the same lock is already held by the same context, and `-EDEADLK` tells the caller to back off. On `-EDEADLK`, the caller releases all locks acquired under the context, blocks on the contended lock through the slowpath helper, and then retries the remaining locks. `ww_acquire_done()` optionally marks the transition from acquisition to use, and `ww_acquire_fini()` must run after all associated mutexes have been unlocked. Single-lock users may pass a NULL context, but mixing single-lock and context-based locking within the same class is explicitly forbidden.

## Dependencies
The header depends on `linux/mutex.h`, `linux/rtmutex.h`, and `linux/instruction_pointer.h`. `CONFIG_PREEMPT_RT` switches `WW_MUTEX_BASE` from `mutex` to `rt_mutex`; `CONFIG_DEBUG_MUTEXES`, `CONFIG_DEBUG_RT_MUTEXES`, `CONFIG_DEBUG_LOCK_ALLOC`, and `CONFIG_DEBUG_WW_MUTEX_SLOWPATH` add class checks, lockdep tracking, first-lock fake maps, and deadlock injection state. It also relies on current task state, lockdep annotations, `atomic_long_t`, and compiler context-analysis attributes.

## Integration Points
The declarations are implemented by the kernel locking subsystem and are used by subsystems such as graphics memory managers that lock many peer objects without a stable global order. The lockdep maps integrate ww transactions with lock dependency validation. The RT branch allows the same API to participate in realtime kernel mutex semantics without changing call sites.

## Risks
The API relies on strict protocol: an acquire context must not outlive its task, must be finalized by the same task, and must not be freed while active. Callers that ignore `-EDEADLK`, keep other ww locks held while calling the slowpath, reuse a context after `ww_acquire_done()`, or mix classes and contexts can hide deadlocks or trigger debug warnings. The `ww_mutex_lock_slow()` helper intentionally discards the return from `ww_mutex_lock()`, so it should only be used after the documented die case. Destroy is a no-op for RT mutex builds, so lifecycle validation differs by configuration.

## Test/Build Signals
Useful build signals are successful compilation under `CONFIG_PREEMPT_RT`, `CONFIG_DEBUG_MUTEXES`, `CONFIG_DEBUG_RT_MUTEXES`, `CONFIG_DEBUG_LOCK_ALLOC`, and `CONFIG_DEBUG_WW_MUTEX_SLOWPATH`. Runtime signals include lockdep reports for mixed contexts or bad nesting, debug warnings for double finalization or slowpath misuse, and functional tests that exercise `-EDEADLK`, `-EALREADY`, interruptible waits, trylock behavior, and lock release ordering.
