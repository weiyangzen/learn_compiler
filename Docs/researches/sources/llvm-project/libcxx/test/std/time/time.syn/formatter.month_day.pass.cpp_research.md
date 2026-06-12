# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.month_day.pass.cpp

## Purpose
This test covers `std::formatter<std::chrono::month_day, CharT>`. It verifies default `month/day` rendering, invalid month/day diagnostic strings, month-name exception behavior, localized month and day specifiers, invalid conversion rejection, and chrono format parser diagnostics.

## Important APIs/Data Structures
- `std::chrono::month_day`, built from `std::chrono::month` and `std::chrono::day`.
- Month specifiers `%b`, `%B`, `%h`, `%m`, `%Om` and day specifiers `%d`, `%e`, `%Od`, `%Oe`.
- Valid edge values such as day `31`, semantically questionable but structurally valid pairs such as `February/31`, and invalid day values like `32`, `99`, `100`, and `255`.
- Platform-specific locale branches for Windows, AIX, Apple, FreeBSD, and default POSIX-like behavior.

## Control Flow
`test_no_chrono_specs` checks default output for valid and invalid combinations of month and day, including fill/alignment. `test_valid_values` checks that invalid months throw when month-name specifiers are requested, then runs a table of month/day values across C-locale, French global locale, and Japanese explicit locale formatting. `test` adds invalid-type coverage, parser-error cases, and precision rejection. `main` repeats for `char` and optional `wchar_t`.

## Dependencies
The file depends on `<chrono>`, `<format>`, localization, and the local formatter test framework. Lit metadata excludes pre-C++20 modes, no-localization, GCC always-inline FIXME, and marks missing floating-point `to_chars` as XFAIL. It is also XFAILed on MSVC pending investigation and requires French and Japanese UTF-8 locales.

## Integration Points
`month_day` combines the behavior of the standalone `month` and `day` formatters, so regressions here often reveal mistakes in composite formatter forwarding. It is also a source of expectations for larger calendar objects that include month/day fields.

## Risks
The test intentionally formats invalid day values with chrono day specifiers, and platform C libraries disagree about out-of-range day formatting. Windows has particularly different empty-output behavior for invalid days, reflected in conditional expected strings. Month-name specifiers must throw for invalid months even when the day component is otherwise acceptable.

## Test/Build Signals
Passing means composite month/day formatting handles default diagnostics, valid localized fields, invalid component propagation, parser errors, and narrow/wide character paths. XFAIL on MSVC documents a known unresolved portability issue rather than a newly introduced failure.
