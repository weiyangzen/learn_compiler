# Research: sources/linux/drivers/clocksource/timer-sprd.c

## Purpose
This file supports two Spreadtrum timer roles: a standard clockevent timer and a persistent 64-bit suspend-capable clocksource timer.

## Important APIs/Data Structures
Two static `timer_of` wrappers are used: `to` for the event timer and `suspend_to` for the persistent source timer. The persistent source is exported as `suspend_clocksource` with custom enable/disable hooks.

## Control Flow
`sprd_timer_init()` initializes the event timer through `timer_of`, enables its interrupt, and registers the clockevent. `sprd_suspend_timer_init()` initializes the second timer node and registers a nonstop 64-bit clocksource whose enable hook loads all-ones into the counter and starts periodic free-running mode.

## Dependencies
The file depends on `timer-of`, MMIO access, and the generic clockevent/clocksource frameworks.

## Integration Points
It binds to `"sprd,sc9860-timer"` for the event device and `"sprd,sc9860-suspend-timer"` for the persistent source device.

## Risks
The main event timer code never defines a separate sched_clock/clocksource, so systems depend on another source for generic timekeeping. The persistent source read path depends on shadow high/low registers staying coherent across retry loops.

## Test/Build Signals
Signals include working event IRQ delivery, successful registration of the suspend-nonstop clocksource, and enable/disable hooks that can start and stop the 64-bit persistent counter.
