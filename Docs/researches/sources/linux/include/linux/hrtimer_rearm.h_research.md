# Research: sources/linux/include/linux/hrtimer_rearm.h

## Purpose
This header provides optional deferred hrtimer rearm helpers controlled by `CONFIG_HRTIMER_REARM_DEFERRED`.

## Important APIs/Data Structures
Enabled builds declare `__hrtimer_rearm_deferred` and define inline helpers `hrtimer_test_and_clear_rearm_deferred_tif`, `hrtimer_rearm_deferred_user_irq`, `hrtimer_rearm_deferred_tif`, `hrtimer_rearm_deferred`, and `hrtimer_test_and_clear_rearm_deferred`. `TIF_REARM_MASK` combines reschedule and hrtimer rearm thread flags.

## Control Flow
IRQ exit, syscall return, or scheduler paths check `_TIF_HRTIMER_REARM`; if it is set and no higher-priority reschedule work should run first, the helper clears the flag and performs deferred rearming with interrupts disabled where required.

## Dependencies
When enabled, it includes `linux/thread_info.h` and uses thread flags, lockdep IRQ assertions, and reschedule flag definitions.

## Integration Points
Hrtimer, scheduler, and entry/exit code include this to reduce clockevent reprogramming at sensitive points.

## Risks
Ordering against need-resched flags is subtle. Clearing the TIF bit too early or rearming with interrupts in the wrong state can lose timer programming or increase latency.

## Test/Build Signals
Build with the config enabled and disabled. Runtime tests should cover syscall return, IRQ exit, scheduler entry, lazy reschedule interactions, and hrtick-heavy workloads.
