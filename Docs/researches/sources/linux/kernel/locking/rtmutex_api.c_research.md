# Research: sources/linux/kernel/locking/rtmutex_api.c

## Purpose
Provides exported RT mutex APIs, futex PI proxy APIs, sysctl registration for PI-chain depth, and PREEMPT_RT mutex API replacements by including `rtmutex.c` with `RT_MUTEX_BUILD_MUTEX`.

## Important APIs/Data Structures
- Exports `rt_mutex_base_init()`, `rt_mutex_lock*()`, `rt_mutex_trylock()`, `rt_mutex_unlock()`, `__rt_mutex_init()`, futex PI helpers, proxy lock helpers, `rt_mutex_adjust_pi()`, and `rt_mutex_postunlock()`.
- Defines global `max_lock_depth` and registers `/proc/sys/kernel/max_lock_depth`.
- PREEMPT_RT section exports `mutex_rt_init_*()`, `mutex_lock*()`, `mutex_trylock()`, and `mutex_unlock()` backed by `struct mutex::rtmutex`.
- Uses `struct rt_wake_q_head` to handle normal and RT-lock wakeups.

## Control Flow
- File defines `RT_MUTEX_BUILD_MUTEX` then includes `rtmutex.c`, making core static helpers available to wrappers.
- RT mutex lock wrappers perform `might_sleep()`, lockdep acquisition, call `__rt_mutex_lock()`, and release lockdep state on failure.
- Trylock calls `__rt_mutex_trylock()` and annotates lockdep on success.
- Unlock releases lockdep then calls `__rt_mutex_unlock()`.
- Futex unlock takes `wait_lock`, either clears owner or marks the next waiter, then performs post-unlock wakeups.
- Proxy lock functions initialize owner state, enqueue waiters for another task, wait for acquisition, and clean up failed waits.
- PREEMPT_RT mutex wrappers map normal mutex APIs onto rtmutex core operations.

## Dependencies
- Depends on `rtmutex.c`, `rtmutex_common.h`, spinlocks, lockdep, sysctl infrastructure, futex PI callers, scheduler PI state, and wake queues.
- PREEMPT_RT mutex support depends on public mutex structures containing an rtmutex base.

## Integration Points
- Public RT mutex API surface for drivers/subsystems that use `struct rt_mutex`.
- Futex PI code calls proxy and futex-specific variants.
- Scheduler priority changes call `rt_mutex_adjust_pi()`.
- PREEMPT_RT redirects regular mutex APIs here rather than using `mutex.c`.

## Risks
- Inclusion of `rtmutex.c` means static helper names and build macros must remain carefully controlled.
- Futex proxy APIs have ownership states where the current task may not be the owner; lockdep classes are adjusted to avoid false recursion on RT.
- Cleanup after interrupted proxy waits must distinguish true cleanup from late lock acquisition.
- PREEMPT_RT mutex trylock is disallowed from interrupt context under debug RT mutexes.

## Test/Build Signals
- Build with `CONFIG_RT_MUTEXES`, `CONFIG_PREEMPT_RT`, futex PI, and `CONFIG_DEBUG_LOCK_ALLOC`.
- Validate sysctl registration and `max_lock_depth` behavior.
- Run futex PI, rtmutex, mutex, and PREEMPT_RT locking tests with lockdep enabled.
