# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.year_month_day_last.pass.cpp

## Purpose

This test validates `std::formatter<std::chrono::year_month_day_last, charT>`. It checks default `year/month/last` rendering, invalid year/month behavior, localized month and date-derived fields, exceptions for fields that require a valid resolved date, and format parser diagnostics.

## Important APIs/Data Structures

- `std::chrono::year_month_day_last` combines `std::chrono::year` with `std::chrono::month_day_last`.
- The tested values use valid and invalid `std::chrono::year` and `std::chrono::month` components.
- Assertions use `check`, `check_exception`, and `check_invalid_types`.
- Specifier coverage mirrors full date formatting where a last-day date can be resolved: month names/numbers, year and era fields, weekday fields, day-of-year, week numbers, ISO week fields, and localized date fields.

## Control Flow

The file follows the same harness pattern as other chrono formatter tests: `main` instantiates `test<char>()` and conditionally `test<wchar_t>()`. The default-format helper checks valid `1970/Jan/last`, alignment/fill variants, invalid month output, and invalid year output. Invalid-value helpers distinguish fields that can format a component, such as a valid month name with an invalid year, from fields that require a valid resolved calendar date and must throw. Valid-value helpers exercise month/day/year and full date-derived specifiers across C, French global, and Japanese supplied locales.

## Dependencies

Dependencies are the libc++ chrono formatter test harness plus `<chrono>`, `<format>`, and `<locale>`. The file requires French and Japanese UTF-8 locales and contains platform-specific expectations for locale output, especially Japanese month abbreviations, alternative numerals, and era fields. It also depends on chrono's ability to resolve the last day of a valid month/year pair before computing weekday and week fields.

## Integration Points

This test bridges component formatting and resolved-date formatting. `year_month_day_last` has a symbolic `last` component in default output, but chrono specifiers often require conversion to the actual last day of the month. Formatter code that shares date-resolution logic with `year_month_day` and month validation logic with `year_month` is covered here.

## Risks

The primary risk is confusing component validity with resolved-date validity. A valid month can format its name even when the year is invalid, but weekday, week, and day-of-year fields must reject an invalid date. Leap-year and month-length calculations are implicit in last-day resolution. Locale and platform variation adds the same fragility seen in the other calendar formatter tests.

## Test/Build Signals

The lit metadata for this file disables unsupported pre-C++20 and no-localization configurations and carries the common `GCC-ALWAYS_INLINE-FIXME` and floating-point `to_chars` expected-failure markers. It requires French and Japanese UTF-8 locales. Passing indicates that `year_month_day_last` default formatting, date resolution, localized output, invalid-state exceptions, and parser diagnostics behave consistently.
