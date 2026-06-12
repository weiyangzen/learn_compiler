# Research: sources/linux/include/linux/clocksource.h

## Purpose
This header defines the clocksource abstraction for free-running counters used by Linux timekeeping.

## Important APIs/Data Structures
`struct clocksource` describes the read callback, mask, multiplier/shift, max idle/cycle values, rating, ID, VDSO mode, flags, optional enable/disable/suspend/resume hooks, watchdog hooks, and module owner. `struct clocksource_base` describes a base clock relationship. Helpers convert frequency to multipliers and cycles to nanoseconds.

## Control Flow
A hardware timer driver initializes a `clocksource`, sets its frequency and rating, then registers it using `clocksource_register_hz()` or `clocksource_register_khz()`. The timekeeping core selects and reads clocksources, watchdog code can mark them unstable, and suspend/resume paths notify clocksources around low-power states.

## Dependencies
The header depends on Linux time, list, timer, OF, init, IO, div64, `clocksource_ids.h`, and VDSO clocksource definitions.

## Integration Points
It integrates hardware counter drivers with generic timekeeping, watchdog validation, VDSO fast time reads, OF/ACPI timer declaration, and MMIO clocksource helpers.

## Risks
Wrong mask, frequency, mult, or shift values directly corrupt timekeeping. `clocksource_cyc2ns()` is intended for deltas, not absolute cycle values. Ratings influence source selection and should not be inflated. Watchdog flags determine stability handling.

## Test/Build Signals
Build signals include timer declaration macros and architecture-specific clocksource init. Runtime signals include successful clocksource registration, selection by rating, watchdog stability, and sane cycle-to-nanosecond conversion under suspend/resume.
