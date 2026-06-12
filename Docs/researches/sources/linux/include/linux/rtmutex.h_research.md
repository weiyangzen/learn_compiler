# Research: sources/linux/include/linux/rtmutex.h

## Purpose
This header defines the public real-time mutex interface: blocking mutual exclusion with priority inheritance support.

## Important APIs/Data Structures
`struct rt_mutex_base` stores the waiter lock, priority-ordered waiter tree, and owner pointer. `struct rt_mutex` wraps the base and optional lockdep map. APIs include `rt_mutex_base_init()`, `rt_mutex_base_is_locked()`, `rt_mutex_owner()`, `rt_mutex_init()`, `DEFINE_RT_MUTEX`, `__rt_mutex_init()`, `rt_mutex_lock()`, nested lock variants, interruptible/killable locking, `rt_mutex_trylock()`, and `rt_mutex_unlock()`.

## Control Flow
Callers initialize an rtmutex, acquire it through blocking or trylock APIs, and release it through `rt_mutex_unlock()`. Waiters are tracked in an rb-tree so priority inheritance logic can find the top waiter. Debug-lock builds route through nested/lockdep-aware entry points.

## Dependencies
The header depends on compiler annotations, linkage, rb-tree types, raw spinlock types, task structures, lockdep, and `CONFIG_RT_MUTEXES`/debug configs.

## Integration Points
RT mutexes back PREEMPT_RT locking primitives and are used directly by code needing PI-aware blocking locks. `rwbase_rt`, RT rwlocks, and RT rwsems compose around `rt_mutex_base`.

## Risks
Owner pointer bits encode waiter state under `CONFIG_RT_MUTEXES`; users must use helpers rather than raw owner comparisons. Lockdep names and class keys must remain stable for meaningful diagnostics. Incorrect use in atomic contexts can sleep unexpectedly.

## Test/Build Signals
Build with `CONFIG_RT_MUTEXES`, `CONFIG_DEBUG_RT_MUTEXES`, and `CONFIG_DEBUG_LOCK_ALLOC`. Runtime tests should exercise priority inheritance, interruptible/killable waits, trylock, nested lockdep classes, and task-free debug cleanup.
