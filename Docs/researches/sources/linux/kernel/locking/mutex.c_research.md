# Research: sources/linux/kernel/locking/mutex.c

## Purpose
Implements the regular non-RT Linux mutex fast paths, slow paths, wound/wait mutex integration, contention tracing, and the shared `atomic_dec_and_mutex_lock()` helper. Under `CONFIG_PREEMPT_RT`, most mutex APIs are supplied by `rtmutex_api.c`; this file still exports lock contention tracepoints and the atomic decrement helper.

## Important APIs/Data Structures
- Public exports include `mutex_lock()`, `mutex_unlock()`, `mutex_trylock()`, interruptible/killable/IO variants, nested lockdep variants, `ww_mutex_lock()`, `ww_mutex_lock_interruptible()`, `ww_mutex_trylock()`, `ww_mutex_unlock()`, `mutex_is_locked()`, `mutex_get_owner()`, init helpers, and `atomic_dec_and_mutex_lock()`.
- `struct mutex` state is encoded in `lock->owner`, where the task pointer is combined with `MUTEX_FLAG_WAITERS`, `MUTEX_FLAG_HANDOFF`, and `MUTEX_FLAG_PICKUP`.
- `struct mutex_waiter` entries live on waiter stacks and are organized as a circular list anchored by `lock->first_waiter`.
- Optional optimistic spinning uses `lock->osq` from `osq_lock.c` when `CONFIG_MUTEX_SPIN_ON_OWNER` is enabled.
- Wound/wait paths use `struct ww_mutex` and `struct ww_acquire_ctx` through `ww_mutex.h`.

## Control Flow
- Initialization clears `owner`, initializes `wait_lock`, clears `first_waiter`, initializes the OSQ if configured, and runs debug setup.
- Fast lock attempts use `__mutex_trylock_fast()` or `__mutex_trylock_common()` with acquire semantics on the owner word.
- `__mutex_lock_common()` first tries fast acquisition and optimistic spinning, then takes `wait_lock`, enqueues a waiter, records `current->blocked_on`, sleeps in the requested task state, and retries acquisition or handoff pickup.
- Unlock first tries `__mutex_unlock_fast()`. The slow path releases lockdep state, clears owner or preserves handoff state, selects `first_waiter`, queues a wakeup, and optionally transfers owner with `MUTEX_FLAG_PICKUP`.
- WW mutex slow paths insert waiters by stamp order, detect wound/wait conflicts, and may return `-EALREADY`, `-EDEADLK`, or `-EINTR`.
- `atomic_dec_and_mutex_lock()` avoids locking unless the atomic value may reach zero, then locks and performs the final decrement under the mutex.

## Dependencies
- Depends on scheduler state, signal handling, wake queues, raw spinlocks, lockdep/debug locks, OSQ, hung-task blocker reporting, and lock contention tracepoints.
- Includes local `mutex.h` for internal waiter/flag definitions and `ww_mutex.h` for wound/wait helpers.
- Interacts with `task_struct::blocked_lock` and blocked-on helpers so scheduler/debug code can identify blocking mutexes.

## Integration Points
- Kernel users call the exported mutex and ww_mutex APIs through `<linux/mutex.h>` and `<linux/ww_mutex.h>`.
- Lockdep annotations are emitted around slow paths and nested variants.
- Tracepoints `contention_begin` and `contention_end` are created and exported from this file.
- Hung task reporting records mutex blockers and last blocking points.
- The OSQ implementation provides queued optimistic spinning before blocking.

## Risks
- Owner-word bit packing relies on task pointer alignment; incorrect flag handling can corrupt ownership or handoff.
- Handoff and waiter removal are sensitive to ordering between `wait_lock`, task blocked state, and wake queues.
- Optimistic spinning speculatively observes owner task pointers; preemption and owner-on-CPU checks are required to avoid stale dereferences and latency regressions.
- WW mutex code can change fairness and error returns; missed wound/deadlock checks can produce deadlock or false `-EDEADLK`.
- Unlock cannot be used to release objects that may be immediately freed by another task because slow unlock may still access the mutex.

## Test/Build Signals
- Build coverage depends on `CONFIG_PREEMPT_RT`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_DEBUG_MUTEXES`, `CONFIG_MUTEX_SPIN_ON_OWNER`, and WW mutex debug options.
- Runtime signals include lockdep warnings, DEBUG_MUTEXES assertions, hung-task blocker output, and lock contention tracepoints.
- Useful validation is kernel locking selftests, WW mutex users, mutex stress under contention, and PREEMPT_RT/non-RT configuration builds.
