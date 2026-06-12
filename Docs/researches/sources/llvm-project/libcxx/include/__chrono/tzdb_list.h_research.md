# Research: sources/llvm-project/libcxx/include/__chrono/tzdb_list.h

## Purpose
Declares the process-wide tzdb list facade and public functions that expose, reload, and locate time-zone database entries.

## Important APIs and Data Structures
- Primary declarations detected here: `__impl`, `const_iterator`, `=`.
- Important callable surface includes `tzdb_list`, `_LIBCPP_ASSERT_NON_NULL`, `front`, `__front`, `erase_after`, `begin`, `end`, `cbegin`, `cend`, `get_tzdb_list`.
- Configuration macros defined here include `_LIBCPP___CHRONO_TZDB_LIST_H`.
- The header is 111 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The public functions route through an exported singleton-style list implementation. Iteration is intentionally forward-only and immutable from callers, while reload mutates the backing list through ABI functions.

## Dependencies
- Direct listed/unlisted header dependencies are `<version>`, `<__chrono/time_zone.h>`, `<__chrono/tzdb.h>`, `<__config>`, `<__fwd/string.h>`, `<forward_list>`, `<string_view>`.
- Notable gates are `_LIBCPP_HAS_EXPERIMENTAL_TZDB`; `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20 && _LIBCPP_HAS_TIME_ZONE_DATABASE && _LIBCPP_HAS_FILESYSTEM && _LIBCPP_HAS_LOCALIZATION`.

## Integration Points
This is the public access point for process-wide tzdb state and is used directly by `zoned_time` default-zone lookup and `utc_clock` leap-second conversion.

## Risks
Calendar/time code is sensitive to overflow, invalid field combinations, leap/last-day rules, and C++ version gates. Tests should cover boundary values, invalid-but-representable objects, and round trips through sys/local day conversions.

## Test/Build Signals
Build signals are header-only template compilation under C++20 and, where present, experimental tzdb feature macros. Runtime tests should exercise constexpr operations plus ABI-exported calls for tzdb/time-zone functions.
