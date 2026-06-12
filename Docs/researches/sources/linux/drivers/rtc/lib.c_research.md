# Research: sources/linux/drivers/rtc/lib.c

## Purpose
`lib.c` provides shared RTC calendar conversion and validation helpers. It converts between `struct rtc_time`, `time64_t`, and `ktime_t`, calculates month/year day counts, and rejects invalid RTC dates before they reach drivers.

## Important APIs And Data Structures
- Static lookup tables `rtc_days_in_month[]` and `rtc_ydays[][]` encode Gregorian month and year-day offsets.
- Exported helpers: `rtc_month_days()`, `rtc_year_days()`, `rtc_time64_to_tm()`, `rtc_valid_tm()`, `rtc_tm_to_time64()`, `rtc_tm_to_ktime()`, and `rtc_ktime_to_tm()`.
- `struct rtc_time` is the common broken-down time representation used by RTC drivers and framework APIs.

## Control Flow
`rtc_time64_to_tm()` shifts POSIX seconds to a March-based proleptic Gregorian calendar and uses integer arithmetic from the Neri/Schneider algorithm to derive year, month, day, weekday, yearday, and time-of-day fields. `rtc_tm_to_time64()` performs the reverse conversion via `mktime64()`.

`rtc_valid_tm()` checks year lower bound, year overflow, month range, month-specific day count, and hour/minute/second ranges. The ktime helpers wrap the time64 conversions, with `rtc_ktime_to_tm()` rounding nonzero nanoseconds up to the next second.

## Dependencies
- `<linux/rtc.h>` for `struct rtc_time`, `is_leap_year()`, and time APIs.
- `<linux/export.h>` for symbol exports.
- Core time helpers such as `mktime64()`, `ktime_set()`, and `ktime_to_timespec64()`.

## Integration Points
- `interface.c` uses these helpers for validation, range checking, alarm scheduling, timerqueue ordering, and trace values.
- Nearly every RTC chip driver calls `rtc_time64_to_tm()` or `rtc_tm_to_time64()` when hardware stores seconds, and BCD drivers rely on `rtc_valid_tm()` through the core.
- Other kernel subsystems can use the exported symbols for RTC-compatible calendar conversion.

## Risks
- `rtc_time64_to_tm()` supports dates far beyond normal RTC ranges, but individual drivers may not; callers must still enforce hardware limits.
- `rtc_valid_tm()` rejects years before 1970, so drivers representing earlier hardware dates need explicit range handling elsewhere.
- The `tm_yday` assignment is one-based in this implementation; users must follow existing RTC conventions rather than assuming libc `struct tm` semantics everywhere.

## Test/Build Signals
- Build signals are simple because this file has no optional config branches.
- Regression tests should cover leap days, month ends, 1970 lower bound, large future dates, invalid seconds/minutes/hours, and ktime nanosecond rounding.
- Runtime failures usually surface as `-EINVAL` from core RTC read/set/alarm paths.
