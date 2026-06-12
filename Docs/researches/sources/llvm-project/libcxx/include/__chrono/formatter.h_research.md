# Research: sources/llvm-project/libcxx/include/__chrono/formatter.h

## Purpose

Implements `std::formatter` specializations for chrono types with chrono-specific format specs.

## Important APIs and Data Structures

Defines helpers in `std::__formatter` for subseconds, years, centuries, zone offsets, time-zone extraction, validity checks, and `__format_chrono`; defines `__formatter_chrono`; specializes `formatter` for sys/utc/tai/gps/file/local time, durations, calendar components, `hh_mm_ss`, `sys_info`, `local_info`, and `zoned_time`.

## Control Flow

Parsing is delegated to the chrono parser, producing standard format specs and a chrono-spec string. Formatting either uses stream-style fallback or converts the value to `tm`, validates requested fields, handles negative durations, fractional seconds, locale-specific forms, and writes the string to the format context.

## Dependencies

Depends on nearly all chrono component headers, `convert_to_tm`, parser, statically widen, format library internals, localization, string streams, and timezone feature gates.

## Integration Points

Provides the C++20 formatting bridge between chrono types and `std::format`, and is also used indirectly by chrono ostream operators that call `std::format`.

## Risks

This is high-risk surface: chrono spec validation, locale behavior, leap seconds, fractional precision, negative durations, invalid dates, and timezone abbreviations all affect observable formatting. Feature gates must avoid exposing formatters for unavailable TZDB types.

## Test/Build Signals

Tests should cover every formatter specialization, empty and explicit chrono specs, locale-specific output, invalid spec diagnostics, negative durations, fractional seconds, time zones, invalid calendar values, wide-character formatting, and build gates. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
