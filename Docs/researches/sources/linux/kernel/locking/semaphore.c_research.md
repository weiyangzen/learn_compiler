# Research: sources/linux/kernel/locking/semaphore.c

## Purpose
Implements legacy counting semaphores: sleeping locks with a count that may be acquired multiple times and released by any context.

## Important APIs/Data Structures
- Exports `down()`, `down_interruptible()`, `down_killable()`, `down_trylock()`, `down_timeout()`, `up()`, and `sem_last_holder()`.
- `struct semaphore` contains a raw spinlock, count, first waiter pointer, and optional hung-task last holder.
- `struct semaphore_waiter` is a stack waiter containing list node, task pointer, and `up` grant flag.
- Internal helpers include `__sem_acquire()`, `___down_common()`, `__down_common()`, `sem_del_waiter()`, and `__up()`.

## Control Flow
- Down operations take `sem->lock` with IRQ save, decrement count if positive, otherwise enter a slow wait path.
- Slow wait enqueues the current task at the tail of the circular waiter list, sets the requested sleep state, drops the raw spinlock, schedules, and resumes when `waiter.up` is set or signal/timeout occurs.
- `down_trylock()` attempts decrement under the raw spinlock and returns 0 on success, 1 on failure.
- `up()` clears hung-task holder if needed, increments count if no waiters exist, otherwise removes the first waiter, marks it granted, and wakes it after releasing the lock.

## Dependencies
- Depends on raw spinlocks, scheduler sleep states, wake queues, ftrace/lock tracepoints, hung-task blocker support, and public semaphore definitions.
- Uses IRQ-save locking because `up()` and `down_trylock()` may be called from interrupt context and some callers expect uncontended `down()` to work there.

## Integration Points
- Legacy kernel subsystems use semaphores where ownership is not strict or counts exceed one.
- Hung-task detection can report semaphore blockers and last holder.
- Contention tracepoints wrap slow down paths.

## Risks
- `down_trylock()` return value is inverted relative to mutex/spin trylock conventions.
- Unlike mutexes, semaphores do not enforce owner unlock, so misuse can be harder to debug.
- Calling sleeping down variants in interrupt context is only safe when they are guaranteed not to sleep.
- Waiter list manipulation uses stack waiters and first-waiter circular list semantics; removal bugs can lose wakeups.

## Test/Build Signals
- Build with hung-task blocker and lock tracing options.
- Exercise interrupt-context `up()`/`down_trylock()`, signal and timeout waits, FIFO waiter wakeup, and legacy semaphore users.
- Watch for lockdep context warnings, hung-task output, and contention tracepoints.
