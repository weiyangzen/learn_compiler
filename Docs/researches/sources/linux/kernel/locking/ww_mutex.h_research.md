# Research: sources/linux/kernel/locking/ww_mutex.h

## Purpose
This header contains shared wound/wait mutex helper logic used by both regular mutex-backed ww mutexes and RT mutex-backed ww mutexes. It implements waiter ordering, wound/die decisions, context assignment, and unlock context cleanup around the underlying mutex primitive.

## Important APIs/Data Structures
The file abstracts the backend through `MUTEX`, `MUTEX_WAITER`, and `WAIT_LOCK`, selected by `WW_RT`. Backend helpers include `__ww_waiter_first()`, `__ww_waiter_next()`, `__ww_waiter_prev()`, `__ww_waiter_last()`, `__ww_waiter_add()`, `__ww_mutex_owner()`, and wait-lock lock/unlock wrappers. Core ww helpers include `ww_mutex_lock_acquired()`, `__ww_ctx_less()`, `__ww_mutex_die()`, `__ww_mutex_wound()`, `__ww_mutex_check_waiters()`, `ww_mutex_set_context_fastpath()`, `__ww_mutex_check_kill()`, `__ww_mutex_add_waiter()`, and `__ww_mutex_unlock()`.

## Control Flow
A successful acquisition records the active `ww_acquire_ctx` on the `ww_mutex` and increments the context acquired count. Waiters are inserted in stamp priority order while context-less waiters remain FIFO. Wait-die paths wake younger/lesser contexts so they return `-EDEADLK`; wound-wait paths mark a younger holder as wounded and wake it. The fastpath sets context, executes a memory barrier, and checks waiters if the underlying lock shows contention. Unlock decrements the context acquired count and clears `lock->ctx`.

## Dependencies
The code depends on internal mutex or rtmutex waiter layout, raw spinlock wait locks, lockdep annotations, task wake queues, scheduling blocked-on state helpers, and `ww_acquire_ctx` fields such as stamp, class, acquired count, wounded flag, and algorithm mode.

## Integration Points
Regular mutex ww code includes this header without `WW_RT`; `ww_rt_mutex.c` defines `WW_RT` and includes the RT mutex backend. The public ww mutex APIs call into these helpers during trylock, slowlock, lock, unlock, and waiter insertion.

## Risks
Correctness depends on strict waiter ordering, backend-specific locking, and memory barriers pairing fastpath context publication with slowpath waiter insertion. Mixing wait-die and wound-wait in one class would break assumptions. Debug checks catch several misuse cases, but only when debug locking support is enabled.

## Test/Build Signals
The header is compiled indirectly by ww mutex implementations. `test-ww_mutex.c` exercises self-locking, ABBA, cycle, and stress cases that validate this header’s algorithms. RT builds additionally validate the rb-tree waiter traversal path.
