# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.gps_time.pass.cpp

## Purpose
This libc++ conformance test validates `std::formatter<std::chrono::gps_time<Duration>, CharT>` for C++20 chrono formatting. It checks default formatting, the full family of date/time chrono conversion specifiers, locale-sensitive output, invalid format-spec parsing, and unsupported conversion-type rejection for both `char` and, when available, `wchar_t`.

## Important APIs/Data Structures
- `std::chrono::gps_time<Duration>` and `std::chrono::gps_seconds`, with GPS epoch behavior around `1980-01-06 00:00:00`.
- `std::formatter` via `<format>`, exercised through test helpers `check`, `check_exception`, and `check_invalid_types`.
- `std::locale`, `LOCALE_fr_FR_UTF_8`, and `LOCALE_ja_JP_UTF_8` for localized `L` format checks.
- Chrono format specifier groups for year, month, day, weekday, day-of-year, week numbers, ISO week dates, date, time, date-time, and time zone fields.
- `SV` and `MAKE_STRING_VIEW` from the local harness to instantiate narrow and wide expected strings.

## Control Flow
`main` calls `test<char>()` and conditionally `test<wchar_t>()`. `test` runs default-format coverage, then `test_valid_values`, which dispatches to focused helper functions for each chrono specifier category. Each helper builds ordinary and localized format strings, sets a French global locale, optionally passes a Japanese locale explicitly, compares expected output for selected GPS instants, and restores the classic locale. The final block checks invalid conversion types and parser diagnostics such as incomplete `%E`/`%O` modifiers and disallowed precision.

## Dependencies
The source depends on `<chrono>`, `<format>`, locale support, filesystem/tzdb availability, and libc++ test headers `formatter_tests.h`, `make_string.h`, `platform_support.h`, and `test_macros.h`. Lit metadata requires C++20 or later, `fr_FR.UTF-8`, and `ja_JP.UTF-8`; it marks no-filesystem, no-localization, no-tzdb, missing floating-point `to_chars`, missing tzdb, and an always-inline GCC issue as unsupported or expected-failing.

## Integration Points
The test is part of libc++'s `std/time/time.syn` formatter suite and shares most structure with `formatter.sys_time.pass.cpp`, `formatter.local_time.pass.cpp`, and `formatter.tai_time.pass.cpp`. It exercises the formatter implementation that converts GPS-clock time points into civil calendar fields and time-zone-like `%z/%Z` representations.

## Risks
Locale expected strings vary by platform, so the file contains `_WIN32`, `__APPLE__`, `_AIX`, and `__FreeBSD__` branches. GPS-to-civil conversion is sensitive to epoch offsets and the availability of tzdb facilities. The broad invalid-type list is a regression trap: accidentally accepting an unrelated chrono conversion would fail this test. Global locale mutation must be restored, or later tests in the same process could become order-sensitive.

## Test/Build Signals
Passing this file signals that `gps_time` supports default output over negative and positive ranges, fractional seconds, localized alternate calendar fields, week/date/time specifiers, and format parser diagnostics. Skips or XFAILs indicate missing locale, timezone database, filesystem, or floating-point `to_chars` support rather than necessarily a formatter logic failure.
