# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.year_month_day.pass.cpp

## Purpose

This large conformance test validates `std::formatter<std::chrono::year_month_day, charT>`. It covers default ISO date rendering, formatting of invalid calendar dates, localized month/day/year fields, weekday and week calculations derived from a date, alternative numeric and era output, invalid-value exceptions, parser diagnostics, and narrow/wide character support.

## Important APIs/Data Structures

- `std::chrono::year_month_day` is constructed from `std::chrono::year`, `std::chrono::month`, and `std::chrono::day`.
- `check`, `check_exception`, and `check_invalid_types` drive assertions through libc++'s formatter test harness.
- The test covers month/day specifiers (`%b`, `%B`, `%h`, `%m`, `%Om`, `%d`, `%e`, `%Od`, `%Oe`) and full date/week/year specifiers (`%C`, `%D`, `%F`, `%j`, `%g`, `%G`, `%u`, `%U`, `%V`, `%w`, `%W`, `%x`, `%y`, `%Y`, `%Ex`, `%EC`, `%Ey`, `%EY`, `%Ou`, `%OU`, `%OV`, `%Ow`, `%OW`, `%Oy`).
- Locale state is managed through `std::locale`, `LOCALE_fr_FR_UTF_8`, and `LOCALE_ja_JP_UTF_8`.

## Control Flow

`test_no_chrono_specs` checks default formatting and fill/alignment for valid dates and invalid combinations of year, month, and day. `test_invalid_values` exhaustively checks which specifiers throw for invalid days, invalid months, non-leap February 29, and invalid years. `test_valid_md_values` focuses on fields that only require month and day, including platform-specific behavior for out-of-range day values. `test_valid_ymd_values` verifies full date, week, weekday, era, and localized date-format fields for valid dates. `test_valid_values` combines those field groups, and `test` adds invalid-specifier and format parser diagnostics.

## Dependencies

The file includes `<chrono>`, `<format>`, `<locale>`, and libc++ harness headers `formatter_tests.h`, `make_string.h`, `platform_support.h`, `string_literal.h`, and `test_macros.h`. It requires French and Japanese UTF-8 locales. It also depends on platform C-library behavior for `strftime`-like date fields, especially invalid day formatting, French date layouts, Japanese alternative numerals, and era names.

## Integration Points

This is the central calendar-date formatter test in the `time.syn` suite. Composite formatter tests for `year_month_day_last`, `year_month_weekday`, and `year_month_weekday_last` overlap with this file's validation rules for date-derived fields such as weekday, day-of-year, and week-of-year. Formatter implementation changes to month validation, date validity, or locale delegation will surface here.

## Risks

The broad specifier matrix creates a high maintenance surface. Invalid date semantics differ by specifier: month-name fields require a valid month, weekday/week/day-of-year fields require a valid date, and some numeric month/day fields can still format raw components. Platform branches for Windows, AIX, Apple, FreeBSD, and generic libc behavior are easy to break. Locale data changes can affect French abbreviations, Japanese era output, and alternate numeric forms.

## Test/Build Signals

The lit header marks this unsupported for pre-C++20 modes, missing localization, and `GCC-ALWAYS_INLINE-FIXME`; it is expected to fail when floating-point `to_chars` is missing and on MSVC. French and Japanese UTF-8 locales are required. A pass demonstrates correct `year_month_day` formatting for default and chrono-specific forms, proper validation boundaries, localized output, and chrono format parser errors.
