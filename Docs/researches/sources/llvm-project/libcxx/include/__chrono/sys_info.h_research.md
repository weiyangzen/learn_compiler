# Research: sources/llvm-project/libcxx/include/__chrono/sys_info.h

## Purpose

Defines experimental TZDB `chrono::sys_info`, describing a time-zone interval in system time.

## Important APIs and Data Structures

Provides `struct sys_info` with `begin`, `end`, UTC `offset`, daylight-saving `save`, and abbreviation `abbrev`.

## Control Flow

The struct is passive data returned by timezone database queries and consumed by formatting and local-time resolution.

## Dependencies

Depends on experimental TZDB gates, duration, system_clock, time_point, string, and config through included headers.

## Integration Points

Used by `local_info`, exceptions, formatters, ostream output, and timezone database APIs.

## Risks

The interval fields must use `sys_seconds` and represent half-open transition intervals consistently. Abbreviation encoding is narrow string even for wide output, requiring conversion at output sites.

## Test/Build Signals

Tests should cover timezone lookups, interval boundaries, offset/save values, abbreviation output, hashing/formatting consumers, and TZDB build gates. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
