# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.zoned_time.pass.cpp

## Purpose
Validates `std::formatter<std::chrono::zoned_time<...>, CharT>` for `char` and, when available, `wchar_t`. It checks default formatting plus chrono format specifiers for year, month, day, weekday, week numbers, ISO week fields, date, time, date-time, and time-zone fields.

## Important APIs/Data Structures
The test formats `std::chrono::zoned_time`, `sys_time` with several durations, `std::locale`, and `std::format`. It relies on `check` and `check_invalid_types` from `formatter_tests.h`, plus locale macros from `platform_support.h`.

## Control Flow
`main` calls `test<char>()` and optionally `test<wchar_t>()`. Each `test` runs `test_no_chrono_specs`, then grouped valid-value functions, then invalid-specifier validation using a whitelist of supported chrono fields.

## Dependencies
Requires C++20 chrono/format support, filesystem, localization, tzdb, floating-point `to_chars`, and `fr_FR.UTF-8` and `ja_JP.UTF-8` locales. It is XFAILed for missing experimental tzdb.

## Integration Points
Exercises the public formatter surface against the tzdb-backed default zone and named zones such as `Etc/GMT-1`. It integrates with libc++ format diagnostics through `assert_macros` and shared formatter test helpers.

## Risks
Locale output can vary by platform locale data. tzdb-backed abbreviations and offsets are sensitive to database availability. The test also assumes exact libc++ exception messages for invalid chrono specs.

## Test/Build Signals
Lit directives skip pre-C++20 and unavailable tzdb/localization configurations. Passing signals correct zoned-time formatting, locale dispatch, wide-character support, and invalid-specifier rejection.
