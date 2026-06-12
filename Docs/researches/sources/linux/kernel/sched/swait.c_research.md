# Research: sources/linux/kernel/sched/swait.c

## Purpose
`swait.c` implements simple wait queues for scheduler-adjacent users that need a small, exclusive wait-list abstraction with raw-spinlock protection. Simple wait queues wake one waiter at a time or all waiters for completion-style use cases, and they use scheduler wakeup primitives directly.

## Important APIs/Data Structures
The file defines and exports `__init_swait_queue_head()`, `swake_up_locked()`, `swake_up_one()`, `swake_up_all()`, `prepare_to_swait_exclusive()`, `prepare_to_swait_event()`, and `finish_swait()`. It also defines non-exported or scheduler-internal helpers `swake_up_all_locked()`, `__prepare_to_swait()`, and `__finish_swait()`.

The key data structures are `struct swait_queue_head`, which contains a raw spinlock and task list, and `struct swait_queue`, which stores the waiting task and list node. The implementation uses `current`, task states, `TASK_NORMAL`, `try_to_wake_up()`, `wake_up_state()`, list primitives, raw spinlock IRQ save/restore helpers, and signal-pending checks.

## Control Flow
Initialization sets up the raw spinlock, lockdep class/name, and empty waiter list. `__prepare_to_swait()` records `current` in the wait entry and appends it to the queue if not already listed. `prepare_to_swait_exclusive()` performs that operation under the queue lock and sets the current task state. `prepare_to_swait_event()` first checks whether the requested sleep state should be interrupted by a pending signal; on signal it removes the wait entry and returns `-ERESTARTSYS`, otherwise it queues the waiter and sets state.

`swake_up_locked()` assumes the caller holds the queue lock, wakes the first waiter with `try_to_wake_up()`, and removes it from the list. `swake_up_one()` wraps that with IRQ-safe locking. `swake_up_all_locked()` repeatedly wakes one waiter while the caller already holds the lock. `swake_up_all()` splices the wait list to a temporary list, wakes each task, removes each entry, and periodically drops/reacquires the lock to keep hold time bounded.

Finishing a wait sets the current task back to `TASK_RUNNING` and removes the waiter if it is still queued. `finish_swait()` uses `list_empty_careful()` to avoid taking the lock when the waiter is already detached.

## Dependencies
The file includes `sched.h`, which provides scheduler wakeup declarations, task state helpers, locking primitives, list helpers, lockdep support, and error codes. Public declarations for these functions are provided through wait/swait headers outside this file, while `sched.h` also declares `swake_up_all_locked()` and `__prepare_to_swait()` for scheduler-internal users.

## Integration Points
Simple wait queues integrate wait-style blocking with scheduler wakeups through `try_to_wake_up()` and `wake_up_state()`. They are explicitly used by completion-style code paths and contexts that need a minimal wait queue that can be woken from interrupt-disabled or hard interrupt regions through the locked wake-all variant.

## Risks
Correct locking context matters. `swake_up_locked()` and `swake_up_all_locked()` require the caller to hold `q->lock`; using them unlocked corrupts the list. `swake_up_all()` is not for IRQ-disabled callers because it deliberately drops and reacquires the IRQ lock. Signal handling in `prepare_to_swait_event()` must remove the waiter before later `swake_up_one()` calls can see it. Wait entries must be initialized and finished by callers; reusing an entry still on a list can corrupt queue state.

## Test/Build Signals
Build signals include successful compilation of exported swait symbols and scheduler-internal references. Runtime signals include completion users waking one or all waiters, signal-interruptible waits returning `-ERESTARTSYS`, no list corruption warnings, no lockdep complaints around raw spinlock use, and no missed wakeups under concurrent prepare/wake/finish races.
