# Research: sources/linux/drivers/clocksource/timer-cadence-ttc.c

## Purpose
- Implements the Cadence Triple Timer Counter as a clocksource on timer 1 and a clockevent source on timer 2.
- Adds clock-rate notifier support so both roles can adapt when their input clocks change.

## Important APIs and Data Structures
- `struct ttc_timer` is the common per-role backbone with the base address, current frequency, clock handle, and notifier block.
- `struct ttc_timer_clocksource` stores pre/post-change clock-control snapshots for scaling the prescaler safely across rate changes.
- `struct ttc_timer_clockevent` embeds the `clock_event_device` plus its per-role timer state.

## Control Flow
- `ttc_timer_probe()` runs only once due to the static `initialized` guard, maps the timer block, parses the second timer IRQ, reads `timer-width`, discovers which input clock each timer currently selects, and sets up clocksource then clockevent.
- `ttc_setup_clocksource()` enables the clock, registers a clock-rate notifier, configures the timer as a prescaled free-running counter, registers the clocksource, and installs sched_clock.
- `ttc_setup_clockevent()` enables the event clock, registers its notifier, configures interval mode with the same fixed prescaler, requests the IRQ, and registers periodic and one-shot event callbacks.

## Dependencies
- Depends on OF platform probing, clock framework notifiers, sched_clock, and the generic clocksource/clockevent core.
- Hardware programming assumes a fixed prescaler of 2048 and timer-local clock source selection read from the block's clock-control registers.

## Integration Points
- Bound through the built-in platform driver `cdns_ttc_timer` with an OF match table for `cdns,ttc`.
- Exposes `ttc_clocksource` and `ttc_clockevent` devices and a sched_clock reader backed by the source timer's count register.

## Risks
- The fixed prescaler simplifies portability but significantly lowers timer resolution and must be factored into event range expectations.
- The clocksource notifier only accepts near power-of-two clock-rate transitions with bounded error; other changes are rejected with `NOTIFY_BAD`.
- The driver only initializes one TTC block per boot because of the static `initialized` guard.

## Test/Build Signals
- Build-time signal is `builtin_platform_driver_probe()` through the registered platform driver.
- Runtime warnings/errors cover invalid timer base/IRQ acquisition, missing clocks, and inability to register clock notifiers.
- Successful clock-rate changes should trigger `clockevents_update_freq()` for the event path and prescaler rewrite logic for the source path.
