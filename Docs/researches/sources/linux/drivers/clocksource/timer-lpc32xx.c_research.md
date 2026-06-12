# Research: sources/linux/drivers/clocksource/timer-lpc32xx.c

## Purpose
This driver supports NXP LPC32xx-class timers by using one timer instance as a free-running clocksource/sched_clock/delay timer and a second instance as the IRQ-driven clockevent source.

## Important APIs/Data Structures
`struct lpc32xx_clock_event_ddata` stores the event device, MMIO base, and jiffy reload. The file uses `clocksource_mmio_init()`, `sched_clock_register()`, `register_current_timer_delay()`, `clockevents_config_and_register()`, `request_irq()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`lpc32xx_timer_init()` tracks whether a clocksource and a clockevent have already been created; the first successful matching node becomes the free-running timer and the next successful node becomes the clockevent timer. Event programming uses MR0 match/reset/stop behavior, while the interrupt handler clears match status and dispatches the event.

## Dependencies
The driver depends on OF named clocks (`timerclk`), MMIO/IRQ lookup, and the generic timekeeping APIs.

## Integration Points
Multiple DT nodes with the same compatible are expected, but the file enforces a final topology of exactly one clocksource and one clockevent.

## Risks
Initialization order matters because the first usable node becomes the clocksource role and the second becomes the clockevent role. Resource cleanup is also asymmetric because successful early-boot timer registration intentionally keeps mappings and clocks alive.

## Test/Build Signals
Correct runtime signals are one successful `"lpc3220 timer"` clocksource registration, one `"lpc3220 clockevent"` IRQ, and a registered delay/sched clock tied to the clocksource timer counter.
