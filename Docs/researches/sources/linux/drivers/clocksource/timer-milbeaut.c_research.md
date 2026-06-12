# Research: sources/linux/drivers/clocksource/timer-milbeaut.c

## Purpose
This driver configures the Milbeaut peripheral timer block so one channel acts as a down-counting clocksource/sched_clock and another channel acts as the event timer.

## Important APIs/Data Structures
A single static `timer_of to` holds the shared resources and clockevent. Key registration APIs are `timer_of_init()`, `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`mlb_timer_init()` initializes `timer_of`, derives an effective source rate by dividing the parent clock by two, programs the source channel as a reload-down free-running counter, registers the clocksource and sched_clock, initializes the event channel, and registers the clockevent. The IRQ handler clears the underflow flag and dispatches the event.

## Dependencies
It depends on `timer-of` plus generic clocksource and clockevents support.

## Integration Points
The compatible is `"socionext,milbeaut-timer"` and the design assumes two channels in one hardware block, one reserved for timekeeping and one for events.

## Risks
The clocksource rate intentionally differs from the parent rate because of the fixed divide-by-two mode, so any consumer assuming raw clock rate will be wrong. The single static `timer_of` also limits the implementation to one instance.

## Test/Build Signals
Useful signals are successful free-running registration on the source channel, IRQ-driven event delivery on the event channel, and a sched_clock rate equal to `timer_of_rate()/2`.
