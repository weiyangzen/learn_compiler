# Research: sources/linux/kernel/time/tick-legacy.c

## Purpose
This file provides the legacy timer tick path for architectures that do not use generic clockevents. It consolidates the basic periodic tick work: advancing jiffies/wall time when requested, process time accounting, and profiling.

## Important APIs/data structures
The sole API is `legacy_timer_tick(unsigned long ticks)`. It uses global `jiffies_lock`, `jiffies_seq`, `do_timer()`, `update_wall_time()`, `update_process_times()`, and `profile_tick()`.

## Control flow
Callers invoke `legacy_timer_tick()` with interrupts disabled. If `ticks` is nonzero, the function updates jiffies under the jiffies spinlock and seqcount, then updates wall time. Regardless of `ticks`, it performs process accounting using the current IRQ register user-mode state and runs CPU profiling tick handling.

## Dependencies
The implementation depends on legacy architecture timer interrupt paths, timekeeper internals, IRQ register access, scheduler accounting, and profiling. It includes `tick-internal.h` for common tick context but does not use generic clockevent device state.

## Integration points
This path substitutes for `tick-common.c` on platforms that have not converted to generic clockevents. It must preserve the same accounting side effects as the generic periodic handler so scheduler and profiling behavior remain consistent.

## Risks
The function assumes interrupts are disabled and that callers pass the correct number of elapsed ticks. Passing zero intentionally skips timekeeping but still accounts the current tick; passing a wrong positive count skews jiffies and wall time. Because this path bypasses generic clockevent abstractions, it receives less coverage on modern platforms.

## Test/build signals
Signals are architecture builds using legacy timer support and runtime checks that jiffies, wall time, scheduler accounting, and profiling advance correctly from the platform timer interrupt.
