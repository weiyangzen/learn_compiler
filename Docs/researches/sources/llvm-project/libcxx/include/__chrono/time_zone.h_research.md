# Research: sources/llvm-project/libcxx/include/__chrono/time_zone.h

## Purpose
Declares the experimental C++20 time-zone object, including `choose`, `time_zone`, local/sys conversion APIs, and name-based comparison. The implementation is ABI-hidden behind `time_zone::__impl`.

## Important APIs and Data Structures
- Primary declarations detected here: `choose`, `__impl`, `_Duration`, `_Dp`, `=`, `==`, `<=>`.
- Important callable surface includes `__create`, `time_zone`, `name`, `__name`, `get_info`, `to_sys`, `to_local`.
- Configuration macros defined here include `_LIBCPP___CHRONO_TIME_ZONE_H`.
- The header is 188 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The key runtime branch is in `to_sys`: unique local times subtract the first offset, nonexistent times throw unless a `choose` policy is supplied, and ambiguous times either throw or pick earliest/latest. `to_local` asks `get_info` for the active offset and asserts that adding the offset stays within the target duration range.

## Dependencies
- Direct listed/unlisted header dependencies are `<version>`, `<__chrono/calendar.h>`, `<__chrono/duration.h>`, `<__chrono/exception.h>`, `<__chrono/local_info.h>`, `<__chrono/sys_info.h>`, `<__chrono/system_clock.h>`, `<__compare/strong_order.h>`, `<__config>`, `<__memory/unique_ptr.h>`, `<__type_traits/common_type.h>`, `<string_view>`, `<__undef_macros>`.
- Notable gates are `_LIBCPP_HAS_EXPERIMENTAL_TZDB`; `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20 && _LIBCPP_HAS_TIME_ZONE_DATABASE && _LIBCPP_HAS_FILESYSTEM && _LIBCPP_HAS_LOCALIZATION`.

## Integration Points
It integrates with `zoned_time`, `tzdb`, `tzdb_list`, `utc_clock`, `sys_info`, and `local_info`; exported functions are implemented outside the header behind `_LIBCPP_AVAILABILITY_TZDB`.

## Risks
Edge cases cluster around ambiguous/nonexistent local times, offset arithmetic overflow, and the private `__impl` ABI boundary. The TODO comments show unspecified min/max conversion behavior still needs careful tests.

## Test/Build Signals
Build signals are header-only template compilation under C++20 and, where present, experimental tzdb feature macros. Runtime tests should exercise constexpr operations plus ABI-exported calls for tzdb/time-zone functions.
