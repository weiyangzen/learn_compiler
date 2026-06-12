# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.year_month_weekday_last.pass.cpp

## Purpose

This test validates `std::formatter<std::chrono::year_month_weekday_last, charT>`. It focuses on default `year/month/weekday[last]` rendering and invalid-value behavior for the symbolic last weekday of a month.

## Important APIs/Data Structures

- `std::chrono::year_month_weekday_last` combines `std::chrono::year`, `std::chrono::month`, and `std::chrono::weekday_last`.
- `std::chrono::weekday_last` wraps the weekday component being validated.
- `check` and `check_exception` are the primary assertion helpers in this file.
- The tested chrono specifiers include weekday-name and weekday-number fields (`%a`, `%A`, `%u`, `%w`, `%Ou`, `%Ow`), day-of-year (`%j`), and month-name fields (`%b`, `%h`, `%B`).

## Control Flow

`test_no_chrono_specs` verifies default output for a valid January 1970 Monday-last value, alignment/fill formatting, invalid weekday output, invalid month output, and invalid year output. `test_invalid_values` is organized by invalid component: invalid weekday, invalid month, and invalid year. For each group it checks which specifiers throw and which can still format independent components. `test` only runs default and invalid-value checks, then `main` instantiates the test for `char` and conditionally `wchar_t`.

## Dependencies

The file depends on `<chrono>`, `<format>`, `<locale>`, and libc++ harness headers including `formatter_tests.h`, `make_string.h`, `platform_support.h`, `string_literal.h`, and `test_macros.h`. Although the file requires French and Japanese UTF-8 locales through lit metadata, this particular source mainly checks non-localized invalid-state behavior rather than the broader locale matrix present in the larger date tests.

## Integration Points

This file complements `formatter.year_month_weekday.pass.cpp` by testing the `weekday_last` variant. It also shares validation rules with `weekday_last`, `year_month_day_last`, and month formatter tests: weekday-name fields require a valid weekday, month-name fields require a valid month, and date-derived fields require a resolvable valid date.

## Risks

Because the file does not run the full valid localized matrix, it relies on neighboring tests for complete locale coverage. The key behavioral risk is over-validating or under-validating components: invalid month should not block formatting a valid weekday name, while invalid weekday must block weekday-name/number fields and invalid full dates must block `%j`. Future implementation changes to date resolution for "last weekday" could also affect exception boundaries.

## Test/Build Signals

Lit disables the test for pre-C++20 modes, missing localization, and `GCC-ALWAYS_INLINE-FIXME`, and marks it expected-fail when floating-point `to_chars` is missing. It requires French and Japanese UTF-8 locales. Passing shows that `year_month_weekday_last` default formatting and invalid-component exception rules match libc++ chrono formatter expectations.
