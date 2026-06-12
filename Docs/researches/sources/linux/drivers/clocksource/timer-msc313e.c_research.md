# Research: sources/linux/drivers/clocksource/timer-msc313e.c

## Purpose
This driver handles MStar/SStar timer hardware by using one initialization pass for a free-running clocksource/sched_clock/delay timer and later passes for IRQ-backed clockevent instances.

## Important APIs/Data Structures
The file keeps a global clocksource base pointer plus a reusable `clock_event_device msc313e_clkevt`; event instances are wrapped in dynamically allocated `timer_of` objects. Registration uses `timer_of_init()`, `clocksource_mmio_init()`, `sched_clock_register()`, `register_current_timer_delay()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`msc313e_timer_init()` checks a static call counter: the first invocation sets up the clocksource path and subsequent invocations set up clockevents. For SStar variants, the event-side init divides the clock by a fixed hardware divider and programs the divider register before registering the event device.

## Dependencies
It depends on `timer-of`, OF clocks/IRQs, optional ARM delay support, and the generic timekeeping APIs.

## Integration Points
Both `"mstar,msc313e-timer"` and `"sstar,ssd20xd-timer"` use the same source file, with the latter activating the fixed divider logic.

## Risks
Role selection is driven entirely by the order of matching-node initialization, so the DT layout implicitly decides which node becomes the clocksource. The clockevent init also allocates `timer_of` objects without an obvious later free path because this is early-boot setup.

## Test/Build Signals
Expected signals are a first successful clocksource/sched_clock registration, later successful IRQ-backed event registration, and divider programming on SStar hardware.
