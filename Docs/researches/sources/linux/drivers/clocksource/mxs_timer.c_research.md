# Research: sources/linux/drivers/clocksource/mxs_timer.c

## Purpose
- Supports Freescale/NXP MXS TIMROT hardware, using one timer channel for clockevents and a second channel for the clocksource.
- Adapts behavior for two incompatible hardware generations: v1 with a 16-bit source counter and v2 with a 32-bit source counter.

## Important APIs and Data Structures
- Global state is centered on `mxs_timrot_base`, `timrot_major_version`, and a single global `mxs_clockevent_device`.
- Two `set_next_event` implementations exist: one for v1 writing `TIMCOUNT` and one for v2 writing `FIXED_COUNT`.
- Uses `stmp_reset_block()`, `clocksource_register_hz()`, `clocksource_mmio_init()`, `sched_clock_register()`, and `request_irq()`.

## Control Flow
- `mxs_timer_init()` maps registers, enables the clock, resets the block, reads the version register, and configures timer 0 for events and timer 1 for the free-running source.
- `mxs_clocksource_init()` registers either a direct 16-bit clocksource for v1 or an MMIO 32-bit down-counter plus sched_clock for v2.
- `mxs_clockevent_init()` picks the correct next-event implementation, configures oneshot-only clockevents, and registers the IRQ handler that acknowledges then dispatches events.

## Dependencies
- Depends on OF mapping/IRQ/clock access, the STMP reset helper, sched_clock, and the generic MMIO clocksource helper.
- Hardware programming differs by SoC generation and by compatible string used to locate the version register offset.

## Integration Points
- Bound through `TIMER_OF_DECLARE(mxs, "fsl,timrot", mxs_timer_init)`.
- Exposes a `clocksource` named `mxs_timer` and a one-shot `clock_event_device` named `mxs_timrot`.
- Uses `IRQF_IRQPOLL`, indicating the event IRQ path is expected to tolerate some interrupt-controller limitations.

## Risks
- The source/event channel mapping is hard-coded and differs between MX23 and MX28, so version detection is critical.
- v1 only offers a 16-bit clocksource and does not install sched_clock, which changes timekeeping quality across SoCs.
- There is little rollback after source registration succeeds, which is typical for early clock code but still a bring-up hazard.

## Test/Build Signals
- Build-time signal is the `TIMER_OF_DECLARE()` hook for `fsl,timrot`.
- Runtime failures are logged for missing clocks and invalid IRQ mapping.
- Successful bring-up should show version-dependent source registration behavior: direct `clocksource_register_hz()` for v1 and MMIO+sched_clock for v2.
