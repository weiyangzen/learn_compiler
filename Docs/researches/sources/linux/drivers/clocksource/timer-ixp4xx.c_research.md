# Research: sources/linux/drivers/clocksource/timer-ixp4xx.c

## Purpose
This driver uses the IXP4xx timestamp counter as a free-running clocksource/sched_clock and delay source while reserving timer1 for periodic or oneshot clockevents.

## Important APIs/Data Structures
`struct ixp4xx_timer` stores the base, periodic latch value, clockevent, and optional ARM delay timer. Registration uses `clocksource_mmio_init()`, `sched_clock_register()`, `register_current_timer_delay()`, `clockevents_config_and_register()`, `request_irq()`, `TIMER_OF_DECLARE()`, and a watchdog `builtin_platform_driver()`.

## Control Flow
`ixp4xx_of_timer_init()` maps the registers and hard-codes the timer frequency before calling `ixp4xx_timer_register()`. That function resets timer1 and the timestamp counter, registers the clocksource, sets up clockevent callbacks and IRQ handling, and publishes the block to a later watchdog child probe.

## Dependencies
The file depends on OF MMIO/IRQ lookup, ARM delay-timer support, platform-device registration for the watchdog companion, and the generic timekeeping frameworks.

## Integration Points
The timer node is initialized early via `TIMER_OF_DECLARE`, while a later platform-driver probe reuses the already-initialized base address to register an `ixp4xx-watchdog` child device.

## Risks
The timer frequency is hard-coded to 66.666 MHz with a TODO note about fixed clocks in DT, so any hardware variation will skew timing. The driver also assumes the local singleton is valid when the watchdog probe runs.

## Test/Build Signals
Expected signals are successful registration of `"OSTS"` as clocksource, a working `"IXP4XX-TIMER1"` IRQ, and ARM delay-timer availability when that config is enabled.
