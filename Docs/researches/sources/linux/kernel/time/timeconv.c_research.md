# Research: sources/linux/kernel/time/timeconv.c

## Purpose
`timeconv.c` provides `time64_to_tm()`, the kernel helper that converts seconds since the Unix epoch plus an offset into a broken-down UTC/local `struct tm`. It is a standalone arithmetic Gregorian calendar conversion derived from a newer Neri-Schneider style algorithm.

## Important APIs/Data Structures
- `time64_to_tm(time64_t totalsecs, int offset, struct tm *result)`: exported conversion API.
- `struct tm`: output fields populated include seconds, minutes, hours, weekday, year, month, month-day, and year-day.
- Internal constants `SECS_PER_HOUR` and `SECS_PER_DAY`.
- Internal arithmetic variables track days, remainder seconds, computational-calendar century/year/month/day, and leap-year state.

## Control Flow
The function divides total seconds by seconds per day, then adds the caller-provided offset to the intra-day remainder. It normalizes negative or overflowing remainders by moving whole days backward or forward, then fills `tm_hour`, `tm_min`, and `tm_sec`.

Weekday is computed from the known Thursday epoch. The date conversion shifts days into a computational calendar whose year starts in March, derives century and year-of-century with integer arithmetic, computes month/day without iterative month scanning, then maps January/February back into the Gregorian year. The final values are converted to `struct tm` conventions: year since 1900 and zero-based month.

## Dependencies
This file depends on `<linux/time.h>`, `<linux/module.h>`, and kernel division/bit helpers from `<linux/kernel.h>`. It exports `time64_to_tm()` for other kernel users and tests.

## Integration Points
- Called by time formatting, RTC-facing, filesystem, and other kernel code that needs broken-down dates.
- Tested by `sources/linux/kernel/time/time_test.c`.
- The algorithm is independent of timezone databases; callers provide only a fixed seconds offset.

## Risks
- The function relies on carefully chosen unsigned constants and offset bases; small arithmetic changes can silently break far-past or far-future dates.
- `offset` normalization uses loops. Extremely large offsets would be inefficient, though the parameter is an `int` and normal timezone offsets are small.
- It implements proleptic Gregorian arithmetic, not civil timezone or historical calendar transitions.

## Test/Build Signals
- `time_test.c` provides broad day-level regression coverage over 160,000 years.
- Additional useful tests would cover nonzero positive and negative offsets, weekday values, sub-day boundary crossings, and exact epoch behavior.
- Build should confirm `EXPORT_SYMBOL(time64_to_tm)` resolves for modular users.
