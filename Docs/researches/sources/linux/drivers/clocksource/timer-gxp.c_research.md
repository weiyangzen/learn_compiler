# Research: sources/linux/drivers/clocksource/timer-gxp.c

## Purpose
This driver initializes the HPE GXP timer block as a 32-bit MMIO clocksource plus a oneshot clockevent, and also exposes the shared register block to a later watchdog child device.

## Important APIs/Data Structures
`struct gxp_timer` holds the counter register, control register, and embedded `clock_event_device`. Registration uses `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, `request_irq()`, `TIMER_OF_DECLARE()`, and `builtin_platform_driver()`.

## Control Flow
`gxp_timer_init()` allocates state, enables the DT clock, maps registers, sets up the clocksource/sched_clock on the timestamp register, configures the clockevent, and requests the IRQ. `gxp_timer_interrupt()` checks the timer-complete bit, acknowledges it, and forwards to the event handler; `gxp_timer_probe()` later creates a `gxp-wdt` platform child.

## Dependencies
The file depends on OF clock, IRQ, MMIO, and platform-device support, plus the generic Linux clocksource and clockevents frameworks.

## Integration Points
Early boot integration comes from `TIMER_OF_DECLARE(gxp, "hpe,gxp-timer", ...)`; later platform-driver probing on the same compatible spawns the watchdog child using the already-initialized timer state.

## Risks
The driver mixes early timer init and later platform probing through a global `gxp_timer` pointer, so ordering assumptions are critical. It also hard-codes the clockevent registration rate to `TIMER0_FREQ` while the clocksource uses the actual clock rate, which can drift if firmware does not provide a matching 1 MHz timer input.

## Test/Build Signals
Build success depends on the OF timer path, platform driver registration, and watchdog child creation compiling together. Runtime signals are successful clock enable/map, IRQ request, and the debug message reporting the timer IRQ.
