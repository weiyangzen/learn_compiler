# Research: sources/linux/drivers/clocksource/timer-meson6.c

## Purpose
This driver uses Meson6 ISA timer E as a 1 MHz free-running clocksource/sched_clock and timer A as the clockevent source.

## Important APIs/Data Structures
State is mostly global: `timer_base`, the `meson6_clockevent`, and an optional ARM `delay_timer`. Integration uses `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, `request_irq()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`meson6_timer_init()` maps the timer block, configures timer E and timer A to use 1 microsecond input clocks, registers timer E as clocksource/sched_clock, requests the timer A IRQ, and registers the clockevent. The clockevent callbacks stop, program, and restart timer A in periodic or oneshot mode.

## Dependencies
The file depends on OF MMIO/IRQ parsing, the timer mux register layout, and optional ARM delay-timer support.

## Integration Points
It binds to `"amlogic,meson6-timer"` during early timer probing.

## Risks
The design is tightly coupled to a fixed 1 MHz programming model; if the hardware clock muxing is not applied as expected, both timekeeping and event scheduling skew together. There is also no interrupt-status check in the handler, so the requested IRQ must be dedicated.

## Test/Build Signals
Correct signals are successful registration of timer E at 1 MHz, an IRQ-backed clockevent on timer A, and delay-timer registration on ARM builds.
