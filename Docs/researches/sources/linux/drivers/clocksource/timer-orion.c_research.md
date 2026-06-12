# Research: sources/linux/drivers/clocksource/timer-orion.c

## Purpose
This driver uses Marvell Orion timer0 as a free-running down-counter clocksource/sched_clock/delay timer and timer1 as the clockevent source.

## Important APIs/Data Structures
Global state includes `timer_base`, `ticks_per_jiffy`, `orion_clkevt`, and `orion_delay_timer`. It integrates through `clocksource_mmio_init()`, `sched_clock_register()`, `register_current_timer_delay()`, `clockevents_config_and_register()`, `request_irq()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`orion_timer_init()` maps the shared timer/watchdog register block, enables the clock, configures timer0 as a free-running reload counter, registers the clocksource and sched_clock, then requests the timer1 IRQ and registers the clockevent. The event callbacks directly manipulate timer1 reload/value/control registers.

## Dependencies
The file depends on OF clocks, MMIO, IRQ parsing, the delay-timer framework, and generic clocksource/clockevents.

## Integration Points
It binds to `"marvell,orion-timer"` and intentionally shares the register range with the watchdog subsystem.

## Risks
The code assumes timer0 and timer1 are both available and independently controllable inside the shared block. Cleanup on failures is minimal, and the event handler does not inspect per-source status, so the IRQ must correspond only to timer1.

## Test/Build Signals
Signals are successful `"orion_clocksource"` registration, a working `"orion_event"` IRQ, and an ARM delay timer driven from timer0.
