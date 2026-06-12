# Research: sources/linux/drivers/rtc/test_rtc_lib.c

## Purpose
This file is a KUnit test suite for RTC library calendar conversion, specifically `rtc_time64_to_tm()`. It validates long date ranges against an independently advanced expected calendar state.

## Important APIs/Data Structures
- `advance_date()` updates expected year, month, day-of-month, day-of-year, and weekday by one day using `rtc_month_days()`.
- `rtc_time64_to_tm_test_date_range()` performs the shared range test for a caller-provided year count.
- KUnit cases include `rtc_time64_to_tm_test_date_range_1000` and slow `rtc_time64_to_tm_test_date_range_160000`.
- The test uses `RTC_TIMESTAMP_BEGIN_1900` plus a fixed 01:02:03 offset to exercise date and time fields together.

## Control Flow
The range test computes a total number of seconds for whole 400-year Gregorian cycles, initializes expected date state to 1900-01-01 Monday, then iterates one day at a time. On each iteration it calls `rtc_time64_to_tm()` for the expected timestamp and asserts year, month, mday, yday, hour, minute, second, and weekday fields. After assertions, `advance_date()` advances the expected calendar by one day, including month and year rollover.

## Dependencies
The file depends on KUnit, RTC public APIs, `rtc_month_days()`, `rtc_time64_to_tm()`, and `RTC_TIMESTAMP_BEGIN_1900`.

## Integration Points
The suite is registered by `kunit_test_suite(rtc_lib_test_suite)` under the name `"rtc_lib_test_cases"`. It validates shared RTC library behavior used by many RTC drivers and the generic sysfs code when converting seconds to `rtc_time`.

## Risks
The test only covers conversion from seconds to broken-down time; it does not test `rtc_tm_to_time64()` or timezone policy. The 160000-year case is marked slow and may be omitted from default lightweight test runs. The expected calendar logic uses RTC helpers for month lengths, so it is not completely independent of RTC date utilities.

## Test/Build Signals
Build signals are KUnit-enabled RTC test compilation. Passing KUnit output for both cases indicates stable Gregorian conversion across 1000 years and, when slow tests are enabled, 160000 years.
