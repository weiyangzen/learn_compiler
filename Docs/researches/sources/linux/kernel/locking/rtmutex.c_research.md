# Research: sources/linux/kernel/locking/rtmutex.c

## Purpose
Implements the core RT mutex algorithm: blocking mutual exclusion with priority inheritance, deadlock detection, waiter rb-trees, PI-chain propagation, optional WW mutex support, futex support primitives, and RT spin/rwlock substitution helpers.

## Important APIs/Data Structures
- Internal owner encoding uses `struct rt_mutex_base::owner` plus `RT_MUTEX_HAS_WAITERS`.
- `struct rt_mutex_waiter` and `struct rt_waiter_node` come from `rtmutex_common.h`; waiters are stored in both lock waiters and owner task PI waiters rb-trees.
- Key internal functions include `try_to_take_rt_mutex()`, `task_blocks_on_rt_mutex()`, `rt_mutex_adjust_prio_chain()`, `mark_wakeup_next_waiter()`, `remove_waiter()`, `rt_mutex_slowtrylock()`, `rt_mutex_slowunlock()`, `__rt_mutex_trylock()`, and `__rt_mutex_unlock()`.
- When `RT_MUTEX_BUILD_MUTEX` is set, it defines mutex/futex-capable slow locking helpers.
- When `RT_MUTEX_BUILD_SPINLOCKS` is set, it defines RT lock slow paths for sleeping spin/rwlock substitution.

## Control Flow
- Fast acquisition cmpxchg sets owner from NULL to current when no debug slow path is forced.
- Slow acquisition takes `wait_lock`, marks waiter state, enqueues by priority/deadline and WW stamp, updates the owner's PI tree, and walks owner chains to boost priorities or detect deadlocks.
- Waiters sleep or optimistically spin on an on-CPU owner, then retry `try_to_take_rt_mutex()`.
- Unlock fast path cmpxchg clears owner when uncontended. Slow unlock clears waiter state or marks the top waiter for wakeup while preserving priority ordering.
- PI-chain adjustment walks from owner to owner while holding at most a task `pi_lock` and one lock `wait_lock`, requeueing waiter nodes when priorities/deadlines change.
- RT spinlock slow paths use `TASK_RTLOCK_WAIT` and state-preserving scheduling wrappers.

## Dependencies
- Depends on scheduler priority/deadline APIs, task PI state, wake queues, raw spinlocks, signal handling, WW mutex helpers, lock events, lock tracepoints, and optional SMP owner spinning.
- Included by `rtmutex_api.c`, `rwsem.c`, and `spinlock_rt.c` under build macros rather than compiled only as a standalone unit.

## Integration Points
- Public RT mutex APIs are wrapped in `rtmutex_api.c`.
- PI futex operations use proxy lock/unlock/start/wait/cleanup helpers from the API file and internal routines here.
- PREEMPT_RT mutexes and rwsems use the `RT_MUTEX_BUILD_MUTEX` path.
- PREEMPT_RT spinlocks and rwlocks use the `RT_MUTEX_BUILD_SPINLOCKS` path through `spinlock_rt.c`.
- Scheduler code observes and updates `task_struct::pi_blocked_on` and `pi_waiters`.

## Risks
- PI-chain walking is highly race-sensitive; it intentionally drops and reacquires locks and must revalidate chain state after every drop.
- Waiter rb-tree ordering must stay consistent with task priority/deadline changes.
- Owner/waiters-bit transitional states are required to force slow paths; incorrect fixups can leave false waiters or allow illegal fast unlock.
- WW mutex cycles can look like RT mutex deadlocks; the code suppresses some cycles and relies on WW/lockdep to resolve them.
- RT lock substitution must preserve task state and avoid missing wakeups while blocking on what source code calls a spinlock.

## Test/Build Signals
- Build with `CONFIG_RT_MUTEXES`, `CONFIG_PREEMPT_RT`, `CONFIG_DEBUG_RT_MUTEXES`, WW mutex support, futex PI, and SMP owner spinning combinations.
- Runtime validation includes rtmutex selftests, futex PI tests, lockdep, scheduler priority inheritance tests, and RT latency tests.
- Lock event counters such as rtmutex/rtlock slow acquisition, sleep, wake, and deadlock signals are important diagnostics.
