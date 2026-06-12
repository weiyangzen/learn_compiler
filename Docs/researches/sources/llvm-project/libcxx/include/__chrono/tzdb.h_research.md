# Research: sources/llvm-project/libcxx/include/__chrono/tzdb.h

## Purpose
Defines the `tzdb` aggregate that owns time zones, zone links, leap seconds, and lookup helpers for the experimental time-zone database.

## Important APIs and Data Structures
- Primary declarations detected here: `tzdb`.
- Important callable surface includes `__locate_zone`, `locate_zone`, `__throw_runtime_error`, `current_zone`, `__current_zone`, `end`.
- Configuration macros defined here include `_LIBCPP___CHRONO_TZDB_H`.
- The header is 99 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
`locate_zone` first lower-bounds the sorted `zones` vector by name, then lower-bounds `links`; failures throw `runtime_error`. `current_zone` is declared as an exported ABI function because it depends on host configuration.

## Dependencies
- Direct listed/unlisted header dependencies are `<version>`, `<__algorithm/ranges_lower_bound.h>`, `<__chrono/leap_second.h>`, `<__chrono/time_zone.h>`, `<__chrono/time_zone_link.h>`, `<__config>`, `<__memory/addressof.h>`, `<__vector/vector.h>`, `<stdexcept>`, `<string>`, `<string_view>`, `<__undef_macros>`.
- Notable gates are `_LIBCPP_HAS_EXPERIMENTAL_TZDB`; `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20 && _LIBCPP_HAS_TIME_ZONE_DATABASE && _LIBCPP_HAS_FILESYSTEM && _LIBCPP_HAS_LOCALIZATION`.

## Integration Points
It is the lookup layer used by `locate_zone`, `current_zone`, `zoned_traits<const time_zone*>`, and UTC/leap-second conversion code.

## Risks
Calendar/time code is sensitive to overflow, invalid field combinations, leap/last-day rules, and C++ version gates. Tests should cover boundary values, invalid-but-representable objects, and round trips through sys/local day conversions.

## Test/Build Signals
Build signals are header-only template compilation under C++20 and, where present, experimental tzdb feature macros. Runtime tests should exercise constexpr operations plus ABI-exported calls for tzdb/time-zone functions.
