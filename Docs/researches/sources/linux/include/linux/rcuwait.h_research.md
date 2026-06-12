# Research: sources/linux/include/linux/rcuwait.h

## Purpose
This header defines `rcuwait`, a minimal single-task wait primitive whose waiter pointer is accessed with RCU semantics. It is useful when a full wait queue is unnecessary and the wake path needs safe lockless observation.

## Important APIs/Data Structures
The public initializer is `__RCUWAIT_INITIALIZER(name)`, with `rcuwait_init()`, `rcuwait_active()`, `prepare_to_rcuwait()`, `finish_rcuwait()`, and `rcuwait_wake_up()`. Wait macros include `rcuwait_wait_event()` and `rcuwait_wait_event_timeout()`, built on `___rcuwait_wait_event()`.

## Control Flow
The waiter stores `current` with `rcu_assign_pointer()`, sets the task state, checks the condition, handles pending signals for interruptible states, and then executes `schedule()` or `schedule_timeout()`. `finish_rcuwait()` clears the waiter after exit. `rcuwait_active()` uses `rcu_access_pointer()` and is only an estimate without external serialization.

## Dependencies
The header depends on RCU pointer accessors, scheduler signal helpers, task state handling, and errno values. The `struct rcuwait` type is provided by included kernel type headers.

## Integration Points
It integrates with subsystems that serialize wait setup externally but want a compact RCU-visible wake target. The wake implementation pairs memory barriers with `set_current_state()` in the wait loop.

## Risks
The primitive has no internal serialization. Callers must protect `prepare_to_rcuwait()` and `finish_rcuwait()` relative to wakeups. Misusing `rcuwait_active()` as an exact predicate can lose wakeups.

## Test/Build Signals
Build signals include successful compilation of users under scheduler and RCU configs. Runtime validation should stress wake/wait races, interruptible waits returning `-EINTR`, and timeout behavior.
