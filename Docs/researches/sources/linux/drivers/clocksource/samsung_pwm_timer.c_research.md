# Research: sources/linux/drivers/clocksource/samsung_pwm_timer.c

## Purpose
- Reuses Samsung PWM channels as timer hardware, selecting one free channel for a clocksource/sched_clock and another free channel for clockevents.
- Abstracts multiple SoC PWM variants that differ in counter width, divisor encoding, and interrupt-clear behavior.

## Important APIs and Data Structures
- `struct samsung_pwm_clocksource` stores the MMIO base, source register pointer, IRQs, variant data, derived divisors, chosen source/event channel IDs, and cached tick values.
- `struct samsung_pwm_variant` drives all SoC-specific behavior: counter width, divisor base, `TINT_CSTAT` availability, and permanently reserved output channels.
- Important entry points are `samsung_timer_set_prescale()`, `samsung_timer_set_divisor()`, `samsung_clockevent_init()`, `samsung_clocksource_init()`, and `_samsung_pwm_clocksource_init()`.

## Control Flow
- Initialization either comes from the exported legacy helper `samsung_pwm_clocksource_init()` or from DT-specific `*_pwm_clocksource_init()` wrappers that fill `pwm.variant`, parse IRQs, read `samsung,pwm-outputs`, and map the base.
- `_samsung_pwm_clocksource_init()` picks the highest-numbered non-output PWM channel for the clocksource, then the next free channel for the clockevent, prepares the timer clock, and initializes both roles.
- Runtime event control is split across shared helper routines that manipulate the unusual `TCON` layout and clear interrupts through `TINT_CSTAT` on newer variants.

## Dependencies
- Depends on the Linux clock framework, OF helpers, shared spinlock protection, PWM variant metadata from `clocksource/samsung_pwm.h`, and sched_clock.
- Uses raw MMIO register programming rather than the PWM subsystem because it repurposes the hardware directly for timekeeping.

## Integration Points
- Bound through four `TIMER_OF_DECLARE()` compatibles for major Samsung timer families and also exposes a legacy exported init function for non-DT board code.
- Registers a clocksource named `samsung_clocksource_timer`, a sched_clock reader, and a periodic/one-shot clockevent device.
- The channel selection logic integrates with any PWM outputs already claimed in DT by honoring `samsung,pwm-outputs`.

## Risks
- Global singleton state means the code assumes only one active PWM timer provider.
- Channel selection depends on bitmask arithmetic and free-channel ordering; a bad `output_mask` can leave no safe source/event channels.
- The TCON layout has special handling for channel 4 and an inserted numbering gap, making maintenance prone to off-by-one mistakes.

## Test/Build Signals
- Build-time signals are the multiple `TIMER_OF_DECLARE()` hooks and the optional exported legacy init symbol.
- Runtime warnings/errors cover invalid DT output channel indices, mapping failures, timer clock lookup failures, and IRQ request failures.
- Resume hooks for both clocksource and clockevent are explicit, which signals that low-power state correctness was considered in the design.
