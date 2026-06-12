# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.month_day_last.pass.cpp

## Purpose
This file validates `std::formatter<std::chrono::month_day_last, CharT>`, the calendar type representing the last day of a month. It checks default `Mon/last` output, invalid month diagnostics, month-related chrono specifiers, localization, invalid conversion-type rejection, and parser diagnostics.

## Important APIs/Data Structures
- `std::chrono::month_day_last` wrapping a `std::chrono::month`.
- Month specifiers `%b`, `%B`, `%h`, `%m`, and `%Om`.
- Named month constants and invalid month values `0`, `13`, `200`, and `255`.
- French and Japanese locales for localized month names and alternate month numbers.

## Control Flow
`test_no_chrono_specs` verifies default formatting for a valid month and for an invalid month, including ordinary fill/alignment. `test_valid_values` first asserts exceptions for invalid month names, then checks all twelve month values under C-locale, French global locale, and Japanese explicit locale output. `test` calls both helpers and adds invalid-type, malformed-format, and precision-not-allowed checks. `main` runs the template for `char` and optional `wchar_t`.

## Dependencies
The source uses `<chrono>`, `<format>`, `<locale>`, and local headers `formatter_tests.h`, `make_string.h`, `platform_support.h`, `string_literal.h`, and `test_macros.h`. Lit excludes pre-C++20 modes, no-localization, and the GCC always-inline issue, XFAILs missing floating-point `to_chars`, and requires French and Japanese UTF-8 locales.

## Integration Points
The formatter under test reuses month formatting behavior while appending the calendar-specific `/last` representation for default formatting. It belongs with the month composite tests and helps ensure reusable chrono formatter code handles wrapper types without losing invalid-month behavior.

## Risks
Most risk is locale variability in abbreviated/full month names and Japanese alternate digits. Implementations must preserve the difference between default invalid rendering and throwing when a name specifier needs a valid month. Parser diagnostics are shared with other chrono formatter tests, so message changes have broad impact.

## Test/Build Signals
Passing signals that `month_day_last` supports default, localized, invalid, and parser-error paths consistently for narrow and wide characters. Locale or `to_chars` infrastructure gaps are represented by lit requirements/XFAILs.
