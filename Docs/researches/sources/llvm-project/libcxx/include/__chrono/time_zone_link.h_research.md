# Research: sources/llvm-project/libcxx/include/__chrono/time_zone_link.h

## Purpose
Declares `std::chrono::time_zone_link`, the immutable name/target record used for IANA time-zone aliases in the experimental tzdb surface.

## Important APIs and Data Structures
- Primary declarations detected here: `time_zone_link`, `=`, `==`, `<=>`.
- Important callable surface includes `name`, `target`.
- Configuration macros defined here include `_LIBCPP___CHRONO_TIME_ZONE_LINK_H`.
- The header is 80 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
Most logic is constexpr value manipulation: constructors normalize fields, arithmetic delegates to duration/calendar operators, comparisons compare stored fields or converted serial days, and feature blocks expose C++20/C++26 additions conditionally.

## Dependencies
- Direct listed/unlisted header dependencies are `<version>`, `<__compare/strong_order.h>`, `<__config>`, `<__utility/private_constructor_tag.h>`, `<string>`, `<string_view>`, `<__undef_macros>`.
- Notable gates are `_LIBCPP_HAS_EXPERIMENTAL_TZDB`; `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20 && _LIBCPP_HAS_TIME_ZONE_DATABASE && _LIBCPP_HAS_FILESYSTEM && _LIBCPP_HAS_LOCALIZATION`.

## Integration Points
The header participates in the chrono calendar/time-zone stack and interoperates with duration, system/local time aliases, comparison categories, and hash support where enabled.

## Risks
Calendar/time code is sensitive to overflow, invalid field combinations, leap/last-day rules, and C++ version gates. Tests should cover boundary values, invalid-but-representable objects, and round trips through sys/local day conversions.

## Test/Build Signals
Build signals are header-only template compilation under C++20 and, where present, experimental tzdb feature macros. Runtime tests should exercise constexpr operations plus ABI-exported calls for tzdb/time-zone functions.
