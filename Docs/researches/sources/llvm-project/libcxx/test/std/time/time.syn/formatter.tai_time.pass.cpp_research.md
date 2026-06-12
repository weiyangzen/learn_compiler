# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.tai_time.pass.cpp

## Purpose
This file tests `std::formatter<std::chrono::tai_time<Duration>, CharT>` for the TAI clock. It validates default formatting around the TAI epoch, chrono date/time specifier output, localized alternate fields, timezone-like specifiers, invalid conversion types, and parser diagnostics.

## Important APIs/Data Structures
- `std::chrono::tai_time<Duration>` and `std::chrono::tai_seconds`, with zero formatted as `1958-01-01 00:00:00`.
- Duration literals and `std::chrono::milliseconds` for range and fractional-second checks.
- Full chrono specifier groups for civil year/month/day, weekday, day-of-year, week, ISO week, date, time, date-time, and timezone fields.
- Locale machinery using French global locale and Japanese explicit locale.
- Formatter harness helpers `check`, `check_exception`, `check_invalid_types`, and `SV`.

## Control Flow
`test_no_chrono_specs` confirms default output for negative values, the TAI epoch, selected positive instants, range extremes, and milliseconds. The grouped `test_valid_values_*` helpers each define ordinary and localized format strings and compare expected values for representative TAI instants. `test_valid_values` runs every group, including timezone specifier checks. `test` adds invalid-type rejection and malformed-format diagnostics, and `main` instantiates the template for narrow and optional wide characters.

## Dependencies
The test includes `<chrono>`, `<format>`, localization headers, and libc++ test support. Lit requires C++20 or later, filesystem/tzdb/localization support, and French/Japanese UTF-8 locales. It marks missing floating-point `to_chars`, missing experimental tzdb, missing tzdb availability, and the GCC always-inline issue as XFAIL/unsupported.

## Integration Points
`tai_time` formatting shares the same formatter implementation surface as `sys_time` and `gps_time` but with a distinct epoch and timezone database dependency. It helps prove clock-specific conversions feed the common chrono formatter pipeline correctly.

## Risks
Epoch offset mistakes are the primary risk: the same second count must produce different civil dates than `sys_time` or `gps_time`. Locale branches are platform-sensitive, especially Japanese era/alternate digit output. Because the test depends on tzdb features, environmental failures can mask formatter logic issues.

## Test/Build Signals
Passing shows TAI clock instants are decomposed and formatted correctly across default, localized, fractional, range, timezone, and invalid-format paths. XFAILs identify known infrastructure gaps rather than expected assertion mismatches.
