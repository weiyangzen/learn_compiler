# Research: sources/linux/drivers/clocksource/timer-rda.c

## Purpose
This file splits RDA timer hardware into a 64-bit HWTIMER clocksource/sched_clock and a 56-bit OSTIMER clockevent source.

## Important APIs/Data Structures
A static `timer_of rda_ostimer_of` manages the event side, while `struct clocksource rda_hwtimer_clocksource` exposes the source side. Registration uses `timer_of_init()`, `clocksource_register_hz()`, `sched_clock_register()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`rda_timer_init()` initializes the event timer resources through `timer_of`, registers the 64-bit HWTIMER as clocksource and sched_clock at a fixed 2 MHz rate, and then registers the event device. Event callbacks start or stop the OSTIMER with repeat or oneshot semantics, and the IRQ handler clears the OSTIMER interrupt before invoking the event handler.

## Dependencies
The file depends on `timer-of`, MMIO access to the shared timer block, and generic timekeeping support.

## Integration Points
It binds to `"rda,8810pl-timer"` and intentionally uses named DT resources for the event IRQ and base mapping.

## Risks
The clock rate is fixed in the driver instead of being derived from DT or clocks, so any silicon variation would skew both timekeeping and events. The event-side timer width is split across low and control/high fields, so packing mistakes would corrupt deadlines.

## Test/Build Signals
Signals include successful 64-bit clocksource registration, stable sched_clock reads from the locked HWTIMER registers, and working periodic/oneshot interrupts from OSTIMER.
