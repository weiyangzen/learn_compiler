# Research: sources/linux/drivers/clocksource/timer-ti-32k.c

## Purpose
This file registers TI's always-available 32.768 kHz counter as a low-power clocksource and `sched_clock` provider for OMAP/AM platforms.

## Important APIs/Data Structures
- `struct ti_32k` stores the mapped base, the effective counter register address, and the embedded `struct clocksource`.
- `ti_32k_read_cycles()` returns the current 32-bit counter value.
- `ti_32k_timer_enable_clock()` and `ti_32k_timer_module_init()` handle optional `fck`/`ick` clock enables and minimal `ti,sysc` setup.

## Control Flow
- `ti_32k_timer_init()` maps the register space, marks the clocksource suspend-nonstop except on AM43, optionally initializes the parent `ti,sysc` module, detects whether the counter register lives at the legacy or highlander offset, and registers both the clocksource and `sched_clock`.
- Offset selection is driven by `OMAP2_32KSYNCNT_REV_SCHEME` bits in the revision register.

## Dependencies
- OF mapping and compatibility checks, Linux clock framework, `clocksource_register_hz()`, and `sched_clock_register()`.
- Uses `TIMER_OF_DECLARE(ti_32k_timer, "ti,omap-counter32k", ...)` for early registration.

## Integration Points
- Consumed indirectly by `timer-ti-dm-systimer.c`, which checks whether this 32 kHz counter exists before choosing a DM timer clocksource.
- Touches parent `ti,sysc` state by enabling clocks and forcing the module out of idle when needed.

## Risks
- Failure to map or register the clocksource aborts the entire initialization path.
- Only some SoCs expose a separate `ick`; the code treats `-EINVAL` specially, so DT clock naming mismatches can be subtle.
- AM43 deliberately skips `CLOCK_SOURCE_SUSPEND_NONSTOP`, so suspend behavior differs by SoC.

## Test/Build Signals
- Early boot registration via `TIMER_OF_DECLARE`.
- Runtime validation is mostly log-based: successful init prints `OMAP clocksource: 32k_counter at 32768 Hz`, while mapping or registration failures log explicit errors.
