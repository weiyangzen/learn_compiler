# Research: sources/linux/kernel/sched/wait.c

## Purpose

This file implements the generic Linux wait queue primitives used by blocking kernel code to park tasks until an event occurs. It provides wait queue head initialization, waiter insertion/removal, wakeup scanning, interruptible wait helpers, and the `wait_woken()` protocol used by custom wake functions.

## Important APIs and Data Structures

- `struct wait_queue_head` owns a spinlock and list of `struct wait_queue_entry` records.
- `struct wait_queue_entry` carries `flags`, `private`, `func`, and list linkage; common flags include `WQ_FLAG_EXCLUSIVE`, `WQ_FLAG_PRIORITY`, and `WQ_FLAG_WOKEN`.
- Initialization and list management APIs include `__init_waitqueue_head()`, `add_wait_queue()`, `add_wait_queue_exclusive()`, `add_wait_queue_priority()`, `add_wait_queue_priority_exclusive()`, and `remove_wait_queue()`.
- Wake APIs include `__wake_up()`, `__wake_up_locked()`, `__wake_up_locked_key()`, `__wake_up_sync_key()`, `__wake_up_locked_sync_key()`, `__wake_up_sync()`, `__wake_up_on_current_cpu()`, and `__wake_up_pollfree()`.
- Sleep-side APIs include `prepare_to_wait()`, `prepare_to_wait_exclusive()`, `prepare_to_wait_event()`, `finish_wait()`, `do_wait_intr()`, `do_wait_intr_irq()`, `wait_woken()`, `autoremove_wake_function()`, and `woken_wake_function()`.

## Control Flow

Waiters are initialized with `init_wait_entry()` or caller-owned setup, then inserted under `wq_head->lock`. Non-exclusive waiters are inserted near the head; exclusive waiters are inserted at the tail so non-exclusive waiters are normally woken first. Priority waiters may sit at the head and, if exclusive, can consume a wake event before lower-priority entries.

Wakeup starts in public wrappers such as `__wake_up()` or sync/current-CPU variants, which take the wait queue lock and call `__wake_up_common()`. The core scanner invokes each waiter's wake function, stops if a wake function returns a negative value, and decrements `nr_exclusive` only for exclusive waiters whose wake function reports success. Locked variants assume the caller already holds the queue lock.

Wait setup follows a specific race-avoidance ordering: add the entry to the queue, then set the task state while still under the queue lock. `prepare_to_wait_event()` also handles pending signals by removing the waiter and returning `-ERESTARTSYS`, with special care that exclusive waiters selected by a wakeup do not lose the event. `finish_wait()` returns the task to `TASK_RUNNING` and removes the entry if it is still queued.

`wait_woken()` and `woken_wake_function()` implement a flag-based wake protocol. The waiter sets its sleep state, checks `WQ_FLAG_WOKEN`, sleeps with `schedule_timeout()` if needed, then clears `WQ_FLAG_WOKEN` with a barrier. The wake function sets `WQ_FLAG_WOKEN` and calls the default wake function, with explicit memory barriers pairing the condition update and task state transitions.

## Dependencies

The file includes local scheduler internals through `sched.h`. It depends on kernel list primitives, spinlocks, IRQ-save locking, task states, scheduler wake functions such as `default_wake_function()` and `try_to_wake_up()` through wait callbacks, poll key helpers, `kthread_should_stop_or_park()`, `schedule()`, and `schedule_timeout()`.

## Integration Points

These functions are exported broadly (`EXPORT_SYMBOL` and `EXPORT_SYMBOL_GPL`) and back many higher-level wait macros and subsystem-specific waits. `wait_bit.c` uses `prepare_to_wait()`, `prepare_to_wait_exclusive()`, `finish_wait()`, `__wake_up()`, and `autoremove_wake_function()`. Poll/epoll teardown uses `__wake_up_pollfree()`. Kernel code that sleeps on conditions relies on these barriers to avoid missed wakeups on SMP.

## Risks

The main correctness risks are missed wakeups, list corruption, and lock ordering mistakes. Callers must not modify wait queue lists without the queue lock except through documented careful removal paths. Exclusive wakeups require correct `nr_exclusive` values or they can over-wake or starve waiters. `finish_wait()` relies on `list_empty_careful()` and the convention that all other list updates take the lock. The `wait_woken()` protocol is barrier-sensitive; weakening the ordering can create hangs that appear only under concurrency.

## Test and Build Signals

Useful build signals include successful compilation of scheduler and wait-queue users, plus lockdep coverage around `lockdep_assert_held()` paths. Runtime signals include wait/wakeup stress tests, interruptible sleep tests that verify `-ERESTARTSYS`, poll/epoll teardown tests for `POLLFREE`, and scheduler or lockdep reports for sleeping in invalid contexts. No standalone test is present in this file; correctness is mostly validated through subsystem users.
