# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.sys_time.pass.cpp

## Purpose
This test validates `std::formatter<std::chrono::sys_time<Duration>, CharT>` and the `sys_seconds` alias. It covers Unix-clock civil formatting, date/time chrono conversion specifiers, locale-sensitive alternate representations, timezone offset/name specifiers for system time, invalid conversion types, and parser diagnostics.

## Important APIs/Data Structures
- `std::chrono::sys_time<Duration>` and `std::chrono::sys_seconds`, with zero at `1970-01-01 00:00:00`.
- Duration literals for negative, positive, 2038-boundary, wide-range, and millisecond cases.
- Chrono specifier families for year, month, day, weekday, day-of-year, week, ISO week, date, time, date-time, and timezone.
- Locale support via French global locale and Japanese explicit locale.
- `formatter_tests.h` helpers for comparisons, exceptions, and invalid-type sweeps.

## Control Flow
`test_no_chrono_specs` checks default formatting for representative second counts around the Unix epoch and fractional milliseconds. A sequence of `test_valid_values_*` helpers exercises one group of chrono specifiers at a time, using C-locale format strings and `L` localized variants. `test_valid_values` invokes all groups, including `%z/%Z` timezone-like output for `sys_time`. `test` then runs invalid conversion-type checks and standard malformed-format diagnostics. `main` executes for `char` and optional `wchar_t`.

## Dependencies
The source uses `<chrono>`, `<format>`, `<locale>`, and local libc++ test support headers. Lit metadata excludes pre-C++20 modes, no-localization, and GCC always-inline FIXME; it XFAILs missing floating-point `to_chars` and requires `fr_FR.UTF-8` plus `ja_JP.UTF-8`.

## Integration Points
`sys_time` is the baseline clock time-point formatter for UTC-like system time. Other clock tests (`local_time`, `gps_time`, `tai_time`) mirror this file with different epochs or feature requirements, so this test anchors shared chrono formatter behavior.

## Risks
Calendar conversion for negative durations and far future values must be independent of platform `time_t` limits. Week and ISO-week calculations are easy to regress around year boundaries. Locale expectations vary by OS, and `%z/%Z` behavior for a timezone-less `sys_time` must match libc++'s chosen interpretation.

## Test/Build Signals
Passing indicates robust system-clock formatting over broad ranges, fractional seconds, localized fields, timezone specifiers, invalid specifier rejection, and parser diagnostics. Locale-specific failures should be separated from civil calendar algorithm failures when triaging.
