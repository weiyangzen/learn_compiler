# Research: sources/linux/drivers/clocksource/timer-sun4i.c

## Purpose
This file uses Allwinner timer1 as a free-running down-count clocksource and timer0 as the periodic/oneshot clockevent source.

## Important APIs/Data Structures
A single static `timer_of to` holds all shared resources and the event device. Key APIs are `timer_of_init()`, `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`sun4i_timer_init()` initializes `timer_of`, programs timer1 as the permanently running source, conditionally registers `sched_clock` on older SoCs, registers the clocksource, then programs timer0 as the event timer and enables its interrupt. The event callbacks stop timer0, wait for synchronization against timer1, then program/start the next deadline.

## Dependencies
It depends on `timer-of`, MMIO access, OF compatibility checks for sched_clock policy, and the generic timer frameworks.

## Integration Points
The same implementation serves `"allwinner,sun4i-a10-timer"`, `"allwinner,sun8i-a23-timer"`, `"allwinner,sun8i-v3s-timer"`, and `"allwinner,suniv-f1c100s-timer"`.

## Risks
The code subtracts `TIMER_SYNC_TICKS` from oneshot deadlines to compensate for stop/start latency, so very small deadlines are sensitive. Sched_clock registration is gated by machine compatibility to avoid overriding better arch timers on newer SoCs.

## Test/Build Signals
Signals include successful timer1 clocksource registration, timer0 IRQ enablement, and sched_clock registration only on the older compatible machines listed in the source.
