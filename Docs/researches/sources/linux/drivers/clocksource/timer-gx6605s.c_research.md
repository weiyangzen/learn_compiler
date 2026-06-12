# Research: sources/linux/drivers/clocksource/timer-gx6605s.c

## Purpose
- Implements the GX6605S timer block using one counter for one-shot clockevents and a second identical counter at a fixed offset for the clocksource/sched_clock.
- Builds on the generic `timer-of` helper for base, clock, and IRQ resource acquisition.

## Important APIs and Data Structures
- Global `struct timer_of to` owns the mapped base, clock, IRQ configuration, and embedded `clock_event_device`.
- `gx6605s_sched_clock_read()` reads the source timer's `TIMER_VALUE` at `base + 0x40`.
- Key callbacks are `gx6605s_timer_set_oneshot()`, `gx6605s_timer_set_next_event()`, `gx6605s_timer_shutdown()`, and `gx6605s_timer_interrupt()`.

## Control Flow
- `gx6605s_timer_init()` calls `timer_of_init()`, initializes the event timer registers at the base address, and then initializes the source timer registers at `base + CLKSRC_OFFSET`.
- The event side resets the counter, enables IRQ mode, and programs the next timeout by loading `ULONG_MAX - delta` because the hardware interrupts on overflow.
- The source side enables the second timer as a free-running up-counter, registers sched_clock, and registers an MMIO clocksource with `clocksource_mmio_readl_up()`.

## Dependencies
- Depends on `timer-of.h`, sched_clock, OF-based early timer init, and the generic MMIO clocksource helper.
- Assumes the two timer channels are identical and laid out at fixed offsets within one MMIO window.

## Integration Points
- Bound through `TIMER_OF_DECLARE(csky_gx6605s_timer, "csky,gx6605s-timer", gx6605s_timer_init)`.
- Exposes a one-shot dynamic-IRQ clockevent and a clocksource named `gx6605s`.

## Risks
- Event programming relies on overflow semantics, so loading `ULONG_MAX - delta` is essential and easy to misunderstand during maintenance.
- The driver assumes exactly one event timer at offset `0x0` and one source timer at offset `0x40`; other layouts are unsupported.
- The clockevent uses `cpu_possible_mask` even though the underlying hardware is global rather than percpu.

## Test/Build Signals
- Build-time signal is the `TIMER_OF_DECLARE()` hook.
- Runtime validation should include both `timer_of_init()` success and the registration of sched_clock plus the MMIO clocksource.
- The minimum delta is registered as 2 ticks, which is an explicit clue about hardware programming latency.
