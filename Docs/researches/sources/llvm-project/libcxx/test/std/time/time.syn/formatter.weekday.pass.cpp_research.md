# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.weekday.pass.cpp

## Purpose

This test validates `std::formatter<std::chrono::weekday, charT>`. It checks default weekday rendering, numeric weekday specifiers, localized weekday names, invalid weekday behavior, parser diagnostics, and character-type coverage for `char` and optionally `wchar_t`.

## Important APIs/Data Structures

- `std::chrono::weekday` is the tested type.
- `check` verifies successful formatting; `check_exception` verifies formatter parse/runtime diagnostics; `check_invalid_types` verifies specifier/type compatibility.
- `std::locale::global`, `LOCALE_fr_FR_UTF_8`, and `LOCALE_ja_JP_UTF_8` exercise the `L` locale modifier.
- The main specifiers are `%u`, `%Ou`, `%w`, `%Ow`, `%a`, and `%A`.

## Control Flow

`test_no_chrono_specs` checks default formatting for a valid Sunday and an invalid weekday value. `test_valid_values` formats weekdays 0 through 7 under the C locale, French global locale, and supplied Japanese locale. `test_invalid_values` first confirms `%a` and `%A` throw for invalid weekdays, then checks numeric specifier output for invalid values under platform-specific behavior. `test` runs those helpers, validates rejected specifier sets, and checks malformed format strings and disallowed precision.

## Dependencies

The file depends on `<chrono>`, `<format>`, `<locale>`, and libc++ test support headers: `formatter_tests.h`, `make_string.h`, `platform_support.h`, and `test_macros.h`. The French and Japanese UTF-8 locales are required. Platform branches cover Windows, Apple, AIX, FreeBSD, and other libc behavior for invalid weekday numeric output and Japanese alternative digits.

## Integration Points

The test is part of libc++'s chrono formatter conformance suite and shares the formatter test harness with related weekday-indexed and weekday-last tests. It verifies that the formatter extracts the raw weekday encoding and validates only the fields that semantically require a valid weekday name.

## Risks

Invalid `weekday` formatting is implementation- and C-library-sensitive for numeric conversions, so platform conditionals are a maintenance risk. Locale abbreviations and alternative numeric glyphs can vary by installed locale data. The file is also marked `XFAIL: msvc`, so Windows behavior remains a known unresolved portability issue.

## Test/Build Signals

The test is unsupported before C++20, without localization, and under `GCC-ALWAYS_INLINE-FIXME`. It is expected to fail when floating-point `to_chars` is unavailable and on MSVC. It requires French and Japanese UTF-8 locales. A pass indicates libc++ accepts and rejects the correct weekday chrono specifiers, localizes names and alternate digits, and preserves diagnostics for parser errors.
