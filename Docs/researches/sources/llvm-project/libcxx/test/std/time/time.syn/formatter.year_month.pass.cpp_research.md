# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.year_month.pass.cpp

## Purpose

This test validates `std::formatter<std::chrono::year_month, charT>`. It checks default `YYYY/Mon` formatting, alignment/fill behavior, invalid month reporting, month-name exceptions, localized month/year fields, era output, and invalid format diagnostics.

## Important APIs/Data Structures

- `std::chrono::year_month` combines `std::chrono::year` and `std::chrono::month`.
- Month constants such as `std::chrono::January` and `std::chrono::May` are used for valid cases.
- Formatter checks use `check`, `check_exception`, and `check_invalid_types`.
- Specifier coverage includes month fields (`%b`, `%B`, `%h`, `%m`, `%Om`) and year/era fields (`%C`, `%EC`, `%y`, `%Y`, `%Ey`, `%EY`, `%Oy`).

## Control Flow

`test_no_chrono_specs` verifies default output and standard format alignment for valid and invalid months. `test_invalid_values` confirms that `%b` and `%B` throw when the month is invalid. `test_valid_values` compares C-locale, global French-locale, and supplied Japanese-locale results for January 1970 and May 2004. `test` runs those helpers, validates the allowed chrono specifier set, and checks malformed formats and disallowed precision.

## Dependencies

The file depends on C++20 `<chrono>` and `<format>`, localization, and libc++ test headers including `formatter_tests.h`, `make_string.h`, `platform_support.h`, `string_literal.h`, and `test_macros.h`. It requires French and Japanese UTF-8 locales. Platform conditionals capture differences in Japanese month abbreviations and alternative era fields.

## Integration Points

This test sits between the atomic `year` formatter test and full date formatter tests. It verifies that `year_month` formatting composes year and month field handling correctly while not depending on a day or weekday calculation.

## Risks

Invalid-month behavior can regress if month-name formatting attempts to pass raw invalid month numbers into locale APIs without validation. Locale-specific Japanese abbreviations differ across Windows, AIX, Apple, FreeBSD, and other platforms. Era output is dependent on locale database quality and can diverge from expectations across C libraries.

## Test/Build Signals

Lit disables this test before C++20, without localization, and for `GCC-ALWAYS_INLINE-FIXME`. It is `XFAIL` when floating-point `to_chars` is unavailable. Required features are French and Japanese UTF-8 locales. Passing indicates correct default rendering, alignment, localized month/year conversion, invalid month exceptions, and chrono formatter parser behavior.
