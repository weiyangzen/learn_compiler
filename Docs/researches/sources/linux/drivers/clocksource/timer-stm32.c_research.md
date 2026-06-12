# Research: sources/linux/drivers/clocksource/timer-stm32.c

## Purpose
This file supports general STM32 timers as combined clocksource and clockevent devices, with automatic handling for 16-bit versus 32-bit timer widths.

## Important APIs/Data Structures
Each instance allocates a `timer_of` plus `struct stm32_timer_private` that stores the discovered width. Registration uses `timer_of_init()`, `clocksource_mmio_init()`, `sched_clock_register()`, `register_current_timer_delay()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`stm32_timer_init()` allocates the wrapper, initializes resources, optionally resets the hardware, detects width by probing `TIM_ARR`, computes an appropriate prescaler, registers the clocksource, and finally registers the clockevent. Periodic mode is implemented by restarting the timer and re-arming compare interrupts from the interrupt handler.

## Dependencies
The file depends on `timer-of`, OF clock/reset/IRQ lookup, optional delay-timer support, and generic clocksource/clockevents.

## Integration Points
It binds to `"st,stm32-timer"` and allows multiple timers to register, relying on the time framework to select the preferred source while only the first 32-bit timer becomes `sched_clock`.

## Risks
For 16-bit timers the prescaler intentionally reduces the rate to target a manageable tick domain, so event precision differs by width. The code also computes the max delta as `(1 << bits) - 1`, which is fine for 16 bits but would overflow if generalized beyond the 16/32-bit assumption.

## Test/Build Signals
Signals include width-detection logs, successful clocksource registration with width-dependent rating, and `sched_clock`/delay registration only for the first 32-bit-capable instance.
