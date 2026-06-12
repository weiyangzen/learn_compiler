# Research: sources/linux/kernel/time/sleep_timeout.c

## Purpose
This file implements kernel-internal sleeping helpers based on jiffies timers, hrtimers, and convenience millisecond/microsecond wrappers. It provides the common `schedule_timeout*()`, `schedule_hrtimeout*()`, `msleep*()`, and `usleep_range_state()` APIs used by kernel code to block current with timeout semantics.

## Important APIs/data structures
`struct process_timer` combines an on-stack `timer_list` with the task to wake. Exported APIs include `schedule_timeout()`, `schedule_timeout_interruptible()`, `schedule_timeout_killable()`, `schedule_timeout_uninterruptible()`, `schedule_timeout_idle()`, `schedule_hrtimeout_range_clock()`, `schedule_hrtimeout_range()`, `schedule_hrtimeout()`, `msleep()`, `msleep_interruptible()`, and `usleep_range_state()`. The file uses `struct hrtimer_sleeper` for high-resolution sleeps.

## Control flow
`schedule_timeout()` handles `MAX_SCHEDULE_TIMEOUT`, rejects negative values with diagnostics, arms an on-stack timer that calls `wake_up_process()`, schedules away, synchronously deletes and destroys the timer, then returns remaining jiffies clamped to nonnegative. The typed wrappers set the current task state before calling it. `schedule_hrtimeout_range_clock()` handles zero and infinite timeout cases, creates an on-stack hrtimer sleeper, starts it with optional slack, schedules if still pending, cancels/destroys the hrtimer, restores `TASK_RUNNING`, and returns 0 for timer expiry or `-EINTR` for early wake. `msleep*()` loop around jiffy timeouts, and `usleep_range_state()` repeatedly sleeps on an absolute hrtimer range until the minimum deadline has elapsed.

## Dependencies
The file depends on timer wheel APIs, hrtimer sleeper helpers, scheduler state transitions, signal checks, jiffies conversion, delay interfaces, and `tick-internal.h` for timer/nohz integration context. Exported symbols are used widely across drivers and kernel subsystems.

## Integration points
The jiffy path integrates with timer wheel expiration and scheduler wakeups. The hrtimer path integrates with high-resolution timer code and power-friendly slack. `usleep_range_state()` is the preferred non-atomic replacement for busy-waiting `udelay()` when precise spin delay is unnecessary. These helpers indirectly interact with NO_HZ/tick code through timer programming and wakeup deadlines.

## Risks
On-stack timer and hrtimer objects require strict setup/delete/destroy ordering. Callers must set a sleepable task state before invoking timeout helpers; otherwise `TASK_RUNNING` callers do not really sleep. Negative timeouts are treated as bugs but return 0. `msleep()` granularity and slack depend on HZ and timer wheel level, so it is unsuitable for precise short delays. `usleep_range_state()` must guard `max < min` to avoid underflowing the slack calculation.

## Test/build signals
Behavioral signals include timeout return values, signal interruption of interruptible sleeps, hrtimer slack behavior, no on-stack object warnings, and driver tests using `msleep()`/`usleep_range()`. Build coverage is broad because these exports are core kernel APIs.
