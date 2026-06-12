# Research: sources/linux/drivers/clocksource/timer-integrator-ap.c

## Purpose
This file supports Integrator/AP boards by splitting the timer pair into one free-running clocksource/sched_clock instance and one clockevent instance selected through DT aliases.

## Important APIs/Data Structures
The implementation is mostly global-state based: `sched_clk_base`, `clkevt_base`, `timer_reload`, and a static `clock_event_device integrator_clockevent`. It uses `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`integrator_ap_timer_init_of()` maps the timer, enables its clock, consults the `arm,timer-primary` and `arm,timer-secondary` aliases, and routes the node either to `integrator_clocksource_init()` or `integrator_clockevent_init()`. The interrupt handler clears the event timer interrupt and calls the clockevent handler.

## Dependencies
The file depends on OF aliases, OF clocks, MMIO/IRQ parsing, and the shared SP804-style register definitions from `timer-sp.h`.

## Integration Points
The driver only works correctly when board DT aliases identify which timer node is the primary clocksource and which is the secondary clockevent source.

## Risks
The implementation relies on global mutable state and alias-driven role assignment, so misdescribed DT aliases can silently swap or disable timer roles. Cleanup on some early error paths is also minimal because this is intended for early boot.

## Test/Build Signals
Signals of correct operation are successful alias lookup, one timer becoming a sched_clock/clocksource, the other getting an IRQ-backed clockevent, and no "unused" timer messages for expected nodes.
