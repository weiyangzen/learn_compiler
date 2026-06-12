# Research: sources/linux/include/linux/timer.h

## Purpose
Declares the kernel timer-list API, initialization macros, flags, deletion/shutdown helpers, jiffies rounding helpers, CPU hotplug hooks, and timer migration support.

## Important APIs/Data Structures
The header builds on `struct timer_list` from `timer_types.h`. Flags include deferrable, pinned, irqsafe, migrating, and encoded CPU/base bits. Initialization helpers include `DEFINE_TIMER()`, `timer_setup()`, and stack timer setup/destroy. Runtime APIs include `timer_pending()`, `add_timer*()`, `mod_timer()`, `timer_reduce()`, delete/shutdown variants, `timers_init()`, jiffies rounding helpers, hotplug hooks, and `tmigr_isolated_exclude_cpumask()`.

## Control Flow
Callers initialize a timer with a callback, add or modify it with an expiry jiffies value, and later delete or shutdown it. The timer wheel invokes callbacks at expiry, with special handling for deferrable, pinned, and irqsafe behavior.

## Dependencies
The header depends on lists, ktime, debugobjects, lockdep, stringify helpers, timer types, hrtimers, cpumasks, SMP, NO_HZ, and CPU hotplug configuration.

## Integration Points
Almost every delayed kernel subsystem uses timer lists for jiffies-based callbacks. It also connects to debugobjects, lockdep, hrtimer real-time interval handling, CPU hotplug, and timer migration for isolated CPUs.

## Risks
Stack timers must be destroyed when debugobjects are enabled. `timer_delete_sync()` has callback synchronization implications; shutdown variants prevent rearming. Irqsafe timers execute with interrupts disabled and should be used sparingly.

## Test/Build Signals
Build with lockdep, debugobjects, hotplug, SMP, and NO_HZ combinations. Runtime tests should cover add/mod/delete/shutdown races, stack timers, pinned timers, deferrable timers during idle, and jiffies rounding.
