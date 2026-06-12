# Research: sources/llvm-project/libcxx/include/__chrono/zoned_time.h

## Purpose
Defines `zoned_traits`, `zoned_time`, deduction guides, `zoned_seconds`, comparisons, and C++26 hashing for pairing a time-zone representation with a system time.

## Important APIs and Data Structures
- Primary declarations detected here: `zoned_traits`, `_Duration`, `_TimeZonePtr`, `zoned_time`, `_Duration2`, `_TimeZonePtr2`, `_TimeZonePtrOrName`, `_Duration1`, `hash`, `duration`, `zoned_seconds`, `=`, `==`.
- Important callable surface includes `default_zone`, `locate_zone`, `to_sys`, `get_sys_time`, `get_local_time`, `get_time_zone`, `to_local`, `get_info`, `operator`.
- Configuration macros defined here include `_LIBCPP___CHRONO_ZONED_TIME_H`.
- The header is 245 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
Constructors normalize stored time to `sys_time<duration>`. Local-time constructors immediately call `time_zone::to_sys`, so ambiguous/nonexistent local times are resolved or thrown at construction/assignment time.

## Dependencies
- Direct listed/unlisted header dependencies are `<version>`, `<__chrono/calendar.h>`, `<__chrono/duration.h>`, `<__chrono/sys_info.h>`, `<__chrono/system_clock.h>`, `<__chrono/time_zone.h>`, `<__chrono/tzdb_list.h>`, `<__concepts/constructible.h>`, `<__config>`, `<__cstddef/size_t.h>`, `<__functional/hash.h>`, `<__type_traits/common_type.h>`, `<__type_traits/conditional.h>`, `<__type_traits/remove_cvref.h>`, and additional support headers.
- Notable gates are `_LIBCPP_HAS_EXPERIMENTAL_TZDB`; `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20 && _LIBCPP_HAS_TIME_ZONE_DATABASE && _LIBCPP_HAS_FILESYSTEM && _LIBCPP_HAS_LOCALIZATION`; `_LIBCPP_STD_VER >= 26`.

## Integration Points
The header participates in the chrono calendar/time-zone stack and interoperates with duration, system/local time aliases, comparison categories, and hash support where enabled.

## Risks
The assignment from `local_time` explicitly notes a standards/design concern: previously chosen ambiguity policy is not preserved, so nonexistent or ambiguous assignment may throw unexpectedly.

## Test/Build Signals
Build signals are header-only template compilation under C++20 and, where present, experimental tzdb feature macros. Runtime tests should exercise constexpr operations plus ABI-exported calls for tzdb/time-zone functions.
