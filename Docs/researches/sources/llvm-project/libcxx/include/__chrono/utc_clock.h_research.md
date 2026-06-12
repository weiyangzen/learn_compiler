# Research: sources/llvm-project/libcxx/include/__chrono/utc_clock.h

## Purpose
Declares `utc_clock`, UTC time aliases, leap-second accounting, and conversions between UTC and system time for the experimental tzdb build.

## Important APIs and Data Structures
- Primary declarations detected here: `utc_clock`, `_Duration`, `leap_second_info`, `utc_time`, `utc_seconds`, `rep`, `period`, `duration`, `time_point`, `_Rp`, `_Dp`.
- Important callable surface includes `now`, `from_sys`, `to_sys`, `get_tzdb`, `for`, `value`, `get_leap_second_info`.
- Configuration macros defined here include `_LIBCPP___CHRONO_UTC_CLOCK_H`.
- The header is 164 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
`from_sys` and `to_sys` compute leap-second adjustments by querying the current tzdb leap-second vector. They handle positive leap seconds by adding or subtracting accumulated offsets around transition boundaries.

## Dependencies
- Direct listed/unlisted header dependencies are `<version>`, `<__chrono/duration.h>`, `<__chrono/leap_second.h>`, `<__chrono/system_clock.h>`, `<__chrono/time_point.h>`, `<__chrono/tzdb.h>`, `<__chrono/tzdb_list.h>`, `<__config>`, `<__type_traits/common_type.h>`.
- Notable gates are `_LIBCPP_HAS_EXPERIMENTAL_TZDB`; `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20 && _LIBCPP_HAS_TIME_ZONE_DATABASE && _LIBCPP_HAS_FILESYSTEM && _LIBCPP_HAS_LOCALIZATION`.

## Integration Points
The header participates in the chrono calendar/time-zone stack and interoperates with duration, system/local time aliases, comparison categories, and hash support where enabled.

## Risks
Calendar/time code is sensitive to overflow, invalid field combinations, leap/last-day rules, and C++ version gates. Tests should cover boundary values, invalid-but-representable objects, and round trips through sys/local day conversions.

## Test/Build Signals
Build signals are header-only template compilation under C++20 and, where present, experimental tzdb feature macros. Runtime tests should exercise constexpr operations plus ABI-exported calls for tzdb/time-zone functions.
