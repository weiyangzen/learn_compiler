# Research: sources/linux/include/linux/sched/idle.h

## Purpose
Defines idle CPU classification and idle-thread polling helpers used to avoid unnecessary reschedule IPIs and wake idle CPUs.

## Important APIs/Data Structures
Defines `enum cpu_idle_type`, `wake_up_if_idle()`, `__current_set_polling()`, `__current_clr_polling()`, `current_set_polling_and_test()`, `current_clr_polling_and_test()`, and `current_clr_polling()`.

## Control Flow
Idle code sets `TIF_POLLING_NRFLAG` before polling for reschedule requests, uses memory barriers paired with `resched_curr()`, and checks `tif_need_resched()`. Clearing polling folds pending need-resched state so the idle thread exits polling correctly. Without the polling flag support, helpers fall back to need-resched checks and barriers.

## Dependencies
Includes `linux/sched.h`; depends on thread-info flags, architecture or generic bitops, preemption folding, and `TIF_POLLING_NRFLAG` availability.

## Integration Points
Used by idle loop, scheduler wakeup paths, and CPU power management to decide whether a reschedule IPI is needed or an idle CPU can be woken cheaply.

## Risks
Missing memory barriers can race polling-bit visibility against reschedule requests. Calling polling helpers outside the current idle thread context would mutate the wrong thread flags.

## Test/Build Signals
Build with and without `TIF_POLLING_NRFLAG`. Runtime signals include idle wakeup latency tests, nohz idle transitions, and reschedule IPI accounting.
