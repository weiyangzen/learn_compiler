# Research: sources/llvm-project/libcxx/include/__chrono/ostream.h

## Purpose

Provides `operator<<` overloads for C++20 chrono clocks, durations, calendar types, timezone info, and zoned times when localization support is enabled.

## Important APIs and Data Structures

Defines stream insertion for sys/utc/tai/gps/file/local time, `duration`, `day`, `month`, `year`, weekday forms, month/day forms, year/month forms, `hh_mm_ss`, `sys_info`, `local_info`, and `zoned_time`, plus internal `__units_suffix`.

## Control Flow

Most overloads delegate to `std::format` with locale-aware chrono specs. Durations append unit suffixes based on period ratios, and invalid calendar values produce diagnostic text rather than normalized dates.

## Dependencies

Depends on format, statically widened strings, localization, chrono component headers, strings, string_view, ostream, and TZDB gates for timezone types.

## Integration Points

Provides public stream output for chrono types and shares formatting behavior with `formatter.h`.

## Risks

Output is user-visible and locale-sensitive. Unit suffix selection, invalid-value messages, wide-character strings, and TZDB gated overloads must match standard expectations.

## Test/Build Signals

Tests should cover every overload, localized month/weekday names, invalid calendar values, duration suffixes including ratios, wide streams, TZDB types, and builds without localization. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
