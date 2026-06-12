# Research: sources/linux/drivers/clocksource/timer-loongson1-pwm.c

## Purpose
This driver repurposes the Loongson-1 PWM timer as both a clockevent source and a synthetic free-running clocksource built on top of jiffies plus the PWM counter.

## Important APIs/Data Structures
`struct ls1x_clocksource` stores the PWM base, cached ticks-per-jiffy, and embedded `clocksource`; a static `timer_of ls1x_to` provides the clockevent. The implementation uses raw spinlocks, `clockevents_config_and_register()`, `clocksource_register_hz()`, and `TIMER_OF_DECLARE()`.

## Control Flow
Initialization calls `timer_of_init()`, registers the PWM-based clockevent, fills the synthetic clocksource metadata, and registers it. Clockevent handlers program PWM low/high reload values, clear the counter, and restart the timer; the clocksource read path combines `jiffies` with the current PWM count while smoothing underflow races.

## Dependencies
The file depends on `timer-of`, raw spinlock protection, and the generic clocksource/clockevent APIs.

## Integration Points
It binds to `"loongson,ls1b-pwmtimer"` and intentionally uses the same hardware block for both timer roles.

## Risks
The clocksource is not a pure hardware free-run counter; it emulates monotonic time from `jiffies` and the PWM register, so read-side races and delayed interrupt handling are explicitly part of the design. Width is limited to 24 bits.

## Test/Build Signals
Signals include successful timer registration, correct max delta based on `CNTR_WIDTH`, and a stable clocksource that does not appear to move backward during heavy interrupt latency.
