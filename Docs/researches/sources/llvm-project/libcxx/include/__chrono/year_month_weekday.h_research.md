# Research: sources/llvm-project/libcxx/include/__chrono/year_month_weekday.h

## Purpose
Implements nth/last weekday-in-month calendar forms, conversion to `sys_days`/`local_days`, arithmetic, comparisons, validity checks, and hashing.

## Important APIs and Data Structures
- Primary declarations detected here: `year_month_weekday`, `year_month_weekday_last`, `hash`, `+`, `-`, `==`, `/`.
- Important callable surface includes `year_month_weekday`, `year`, `month`, `weekday`, `index`, `weekday_indexed`, `sys_days`, `local_days`, `ok`, `count`.
- Configuration macros defined here include `_LIBCPP___CHRONO_YEAR_MONTH_WEEKDAY_H`.
- The header is 326 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
Most logic is constexpr value manipulation: constructors normalize fields, arithmetic delegates to duration/calendar operators, comparisons compare stored fields or converted serial days, and feature blocks expose C++20/C++26 additions conditionally.

## Dependencies
- Direct listed/unlisted header dependencies are `<__chrono/calendar.h>`, `<__chrono/day.h>`, `<__chrono/duration.h>`, `<__chrono/month.h>`, `<__chrono/month_weekday.h>`, `<__chrono/system_clock.h>`, `<__chrono/time_point.h>`, `<__chrono/weekday.h>`, `<__chrono/year.h>`, `<__chrono/year_month.h>`, `<__chrono/year_month_day.h>`, `<__config>`, `<__cstddef/size_t.h>`, `<__functional/hash.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`; `_LIBCPP_STD_VER >= 26`.

## Integration Points
The header participates in the chrono calendar/time-zone stack and interoperates with duration, system/local time aliases, comparison categories, and hash support where enabled.

## Risks
Calendar/time code is sensitive to overflow, invalid field combinations, leap/last-day rules, and C++ version gates. Tests should cover boundary values, invalid-but-representable objects, and round trips through sys/local day conversions.

## Test/Build Signals
Build signals are header-only template compilation under C++20 and, where present, experimental tzdb feature macros. Runtime tests should exercise constexpr operations plus ABI-exported calls for tzdb/time-zone functions.
