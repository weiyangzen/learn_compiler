# Research: sources/linux/include/linux/wait.h

## Purpose
This header defines Linux wait queue types, initialization helpers, wakeup APIs, and the `wait_event*()` macro family used for sleeping until conditions become true.

## Important APIs/data structures
- `struct wait_queue_entry` stores flags, private data, wake function, and list node.
- `struct wait_queue_head` stores a spinlock and list of entries.
- Flags include exclusive, woken, custom, done, and priority behavior.
- Initialization helpers include `DECLARE_WAITQUEUE`, `DECLARE_WAIT_QUEUE_HEAD`, `init_waitqueue_head()`, `init_waitqueue_entry()`, `DEFINE_WAIT()`, and `DEFINE_WAIT_FUNC()`.
- Queue mutation APIs include add, exclusive add, priority add, remove, and internal list helpers.
- Wake APIs include `__wake_up*()` variants plus macros for normal, interruptible, locked, sync, all, poll, and pollfree wakeups.
- Wait macros include uninterruptible, interruptible, killable, freezable, idle, timeout, high-resolution timeout, exclusive, locked, IO-scheduling, and spinlock/IRQ-lock variants.

## Control flow
Waiters initialize a wait entry, prepare to wait on a queue in a task state, test the condition, schedule if still false, and call `finish_wait()` on exit. Wakers update the condition and call an appropriate `wake_up*()` helper. Exclusive entries limit how many waiters are awakened. Poll wakeups encode event masks as wake keys.

## Dependencies
The header depends on lists, spinlocks, current task access, scheduler state constants, timers, hrtimers, poll types, memory barriers, and lockdep support supplied by included or transitive kernel headers.

## Integration points
Wait queues are a core synchronization primitive used across drivers, filesystems, networking, memory management, poll/epoll, freezer-aware code, and task coordination. `wake_up_pollfree()` explicitly integrates with poll implementations whose waitqueue lifetime is not tied to a file.

## Risks
Lockless `waitqueue_active()` requires the documented memory barrier pairing or holding the queue lock. Conditions must be changed before wakeups and rechecked after scheduling to avoid missed events. Interruptible variants return negative restart errors; callers must handle them. Locked wait macros require matching lock/unlock flavor.

## Test/build signals
Build coverage should include lockdep, freezer, hrtimer, poll, and SMP configurations. Runtime signals include no missed wakeups under stress, correct signal interruption, timeout return values, exclusive wake-one behavior, poll/epoll notifications, and lockdep-clean locked waits.
