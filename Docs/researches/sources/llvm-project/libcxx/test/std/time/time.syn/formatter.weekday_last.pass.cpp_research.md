# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.weekday_last.pass.cpp

## Purpose

This test validates `std::formatter<std::chrono::weekday_last, charT>`. It checks default `weekday[last]` rendering, localized weekday fields, invalid weekday behavior, invalid format diagnostics, and narrow/wide formatter instantiations.

## Important APIs/Data Structures

- `std::chrono::weekday_last` is built from `std::chrono::weekday`.
- `check`, `check_exception`, and `check_invalid_types` are the principal test APIs.
- Locale support uses `std::locale`, `LOCALE_fr_FR_UTF_8`, and `LOCALE_ja_JP_UTF_8`.
- The formatter specifier surface is weekday-specific: `%u`, `%Ou`, `%w`, `%Ow`, `%a`, and `%A`.

## Control Flow

`test_no_chrono_specs` verifies default formatting for a valid Sunday last and an invalid weekday last. `test_valid_values` formats weekdays 0 through 7 in C-locale output, French global-locale output, and Japanese supplied-locale output. `test_invalid_values` checks that weekday-name specifiers throw for invalid weekdays and then records platform-specific numeric output for invalid weekday values. `test` runs all helpers and adds invalid-specifier, malformed-chrono-specifier, end-of-input, modifier, and precision diagnostics.

## Dependencies

The file depends on C++20 `<chrono>` formatter support, `<format>`, localization, and the libc++ test harness headers. It requires installed French and Japanese UTF-8 locales. Conditional branches account for Windows, Apple, AIX, FreeBSD, and other libc differences.

## Integration Points

The file sits beside `formatter.weekday.pass.cpp` and `formatter.weekday_index.pass.cpp`, exercising the same weekday conversion semantics through a different chrono wrapper type. It verifies that the formatter unwraps `weekday_last` to the underlying weekday for chrono specifiers while preserving the special default representation.

## Risks

Invalid weekday numeric formatting varies substantially across C libraries. Locale abbreviations and alternative Japanese numerals are data-dependent. The test is marked `XFAIL: msvc`, so Windows conformance remains incomplete. Since only the weekday component participates in chrono specifiers, regressions can occur if formatter code accidentally requires a fully valid calendar date.

## Test/Build Signals

The lit header disables the test for pre-C++20 modes, missing localization, and `GCC-ALWAYS_INLINE-FIXME`. It expects failure when floating-point `to_chars` is unavailable and on MSVC, and requires French/Japanese UTF-8 locales. Success demonstrates correct `weekday_last` default output, localized weekday formatting, invalid weekday diagnostics, and chrono format parser error handling.
