# Research: sources/linux/kernel/time/sched_clock.c

## Purpose
This file implements generic `sched_clock()` support that extends a low-level hardware or jiffies counter into a monotonic nanosecond value suitable for scheduler timing and tracing. It handles registration of better counters, wrap-safe epoch updates, suspend/resume behavior, and optional IRQ time accounting enablement.

## Important APIs/data structures
The central structure is `struct clock_data`, containing a latch seqcount, two `struct clock_read_data` copies, wrap interval, rate, and active hardware read function. Public functions include `sched_clock_read_begin()`, `sched_clock_read_retry()`, `sched_clock_noinstr()`, `sched_clock()`, `sched_clock_register()`, `generic_sched_clock_init()`, `sched_clock_suspend()`, and `sched_clock_resume()`. Internal helpers include `cyc_to_ns()`, `update_clock_read_data()`, `update_sched_clock()`, and `sched_clock_poll()`.

## Control flow
The default clock reads jiffies until an architecture registers a better counter through `sched_clock_register()`. Registration refuses slower clocks, computes multiplier/shift and wrap duration, preserves continuity by converting the old epoch to nanoseconds, updates both latch copies, starts or updates the wrap polling hrtimer, and enables IRQ time accounting for fast enough rates. Readers use the latch seqcount to pick a stable copy and retry if an update crosses the read. The polling hrtimer periodically snapshots the counter before it wraps. Suspend updates the epoch, cancels the poll timer, and replaces the reader with `suspended_sched_clock_read()`; resume seeds the epoch from the real counter and restarts polling.

## Dependencies
The file depends on clocksource math, hrtimers, jiffies, seqcount latch primitives, syscore registration, scheduler clock interfaces, KCSAN annotations, local IRQ control, and `timekeeping.h`. It also cooperates with IRQ time accounting via `enable_sched_clock_irqtime()`.

## Integration points
Architecture code calls `sched_clock_register()` to install a hardware counter. Scheduler, tracing, and timing code call `sched_clock()` or `sched_clock_noinstr()`. `tick-common.c` freeze/unfreeze paths call `sched_clock_suspend()` and `sched_clock_resume()` around timekeeping suspend. Syscore ops register the same suspend/resume behavior for system suspend.

## Risks
The read path is hot and may run from NMI/noinstr contexts, so instrumentation, locking, and cache layout are sensitive. Registration and epoch updates must preserve monotonic continuity across counter replacement and wrap. Suspend must not allow the underlying stopped counter to make `sched_clock()` jump. The multiplication path uses configured bit width and rate, so wrong registration parameters can cause wrap or conversion errors.

## Test/build signals
Signals include boot logs showing registered sched_clock source, scheduler/tracing monotonicity tests, suspend/resume cycles, IRQ time accounting behavior, and wrap polling on small counter widths. Build coverage should include architectures with and without arch-provided sched_clock readers.
