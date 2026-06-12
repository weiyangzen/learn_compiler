# Research: sources/linux/kernel/sched/completion.c

## Purpose
`completion.c` implements the kernel completion synchronization primitive. Completions provide one-shot or counting wakeup points for tasks waiting for an event, distinct from semaphores because they represent completion of work rather than mutual exclusion.

## Important APIs and Data Structures
- `struct completion` contains `done` state and a simple wait queue `wait`.
- Signaling APIs include `complete_on_current_cpu()`, `complete()`, and `complete_all()`.
- Wait APIs include `wait_for_completion()`, `wait_for_completion_timeout()`, `wait_for_completion_io()`, `wait_for_completion_io_timeout()`, `wait_for_completion_interruptible()`, `wait_for_completion_interruptible_timeout()`, `wait_for_completion_killable()`, `wait_for_completion_state()`, and `wait_for_completion_killable_timeout()`.
- Nonblocking/status APIs include `try_wait_for_completion()` and `completion_done()`.
- Internal helpers include `complete_with_flags()`, `do_wait_for_common()`, `__wait_for_common()`, `wait_for_common()`, and `wait_for_common_io()`.

## Control Flow
`complete_with_flags()` takes the completion wait-queue spinlock, increments `done` unless it is saturated at `UINT_MAX`, wakes one waiter with optional wake flags, and releases the lock. `complete()` uses normal wake flags; `complete_on_current_cpu()` biases wakeup to the current CPU. `complete_all()` sets `done` to `UINT_MAX` and wakes all waiters, making the completion permanently done until reinitialized.

Waiters enter `__wait_for_common()`, call `might_sleep()`, perform lockdep acquire tracking, take the wait lock, and run `do_wait_for_common()`. If `done` is zero, the task is added to the simple wait queue, state is set to the requested sleep state, the lock is dropped, and the selected scheduler action runs. The loop exits on signal, timeout, or completion. On success, `done` is decremented unless saturated by `complete_all()`, and timeout-style APIs return remaining time or one.

Interruptible and killable wrappers translate `-ERESTARTSYS` versus success into their documented return forms. I/O wait variants use `io_schedule_timeout()`.

`try_wait_for_completion()` first checks `done` locklessly for the common unavailable case, then locks and decrements if possible. `completion_done()` checks whether `done` is nonzero and takes/releases the wait lock to synchronize with an in-progress completer before callers free the completion object.

## Dependencies
The file depends on `linux/completion.h`, simple wait queues, scheduler sleep states, raw spinlocks, IRQ save/restore, lockdep completion annotations, signal state checks, `schedule_timeout()`, and `io_schedule_timeout()`.

## Integration Points
Completions are exported for broad kernel use by drivers, kthreads, async initialization paths, and RPC-like synchronization. In this work item, `scftorture.c` uses a completion for its single-CPU RPC-style call-function test. The source is included into the scheduler utility build unit through `build_utility.c`.

## Risks
Callers must not reinitialize a completion after `complete_all()` until all waiters have actually returned. `completion_done()` cannot tell whether waiters remain after `complete_all()` because `done` is saturated. Wait calls sleep and must not be used from atomic context. The primitive's memory-ordering semantics rely on the wait lock and completion acquire/release annotations, so changing lock boundaries is risky.

## Test and Build Signals
Build signals are exported symbol availability and successful inclusion through `build_utility.o`. Runtime tests should cover single wake, wake-all, timeout, interruptible and killable signal interruption, I/O wait variants, nonblocking decrement, and object-free synchronization through `completion_done()`.
