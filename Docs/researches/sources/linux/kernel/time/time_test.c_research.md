# Research: sources/linux/kernel/time/time_test.c

## Purpose
`time_test.c` is a KUnit test suite for `time64_to_tm()`. It verifies Gregorian calendar conversion over a very large date range centered around the Unix epoch, including negative years and leap-year boundaries.

## Important APIs/Data Structures
- `time64_to_tm_test_date_range()`: slow KUnit case that drives the conversion test.
- `is_leap()`, `last_day_of_month()`, `advance_date()`: independent test-side Gregorian date model used to compute expected results.
- `struct tm result`: receives the kernel conversion result.
- `time_test_cases` and `time_test_suite`: KUnit registration data.

## Control Flow
The test computes an 80,000-year offset using 400-year Gregorian cycles and iterates day by day from 80,000 years before 1970 to 80,000 years after 1970. For each day it calls `time64_to_tm(secs, 0, &result)`, derives a day count for diagnostics, compares year/month/month-day/year-day fields, then advances the independent expected date by one day.

## Dependencies
The suite depends on `<kunit/test.h>` and `<linux/time.h>`. It directly targets `time64_to_tm()` from `timeconv.c`; its expected calendar helpers intentionally avoid `is_leap_year()` from RTC code because signed negative years are part of the tested space.

## Integration Points
- Registered through `kunit_test_suite(time_test_suite)`.
- Uses `KUNIT_CASE_SLOW()`, so it is intended for explicit or slow KUnit runs rather than minimal smoke tests.
- Serves as regression coverage for the arithmetic calendar algorithm in `timeconv.c`.

## Risks
- The loop covers tens of millions of days and is marked slow; running it in default test sets can add significant time.
- It checks date fields but not hour/minute/second, weekday, or nonzero offset behavior.
- The expected model is simple and readable but still assumes proleptic Gregorian rules for negative years, matching `time64_to_tm()` expectations.

## Test/Build Signals
- Build with KUnit enabled and include this suite.
- Passing output from the `"time_test_cases"` suite is the main signal.
- Failures include a formatted date/day diagnostic, which should be enough to identify leap-year or month-boundary regressions.
