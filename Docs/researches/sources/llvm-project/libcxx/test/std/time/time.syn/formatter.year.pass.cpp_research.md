# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.year.pass.cpp

## Purpose

This test validates `std::formatter<std::chrono::year, charT>`. It focuses on signed year default formatting, valid and invalid year boundaries, year-related chrono conversion specifiers, locale/era output, padding for extended and negative years, and parser diagnostics.

## Important APIs/Data Structures

- `std::chrono::year` is the tested type.
- `check`, `check_exception`, and `check_invalid_types` provide the test assertions.
- `std::locale` and platform locale macros exercise C-locale, global French locale, and supplied Japanese locale.
- Covered specifiers include `%C`, `%EC`, `%y`, `%Ey`, `%Oy`, `%Y`, and `%EY`.

## Control Flow

`test_no_chrono_specs` checks default formatting over negative years, zero, positive years, and invalid boundary encodings. `test_valid_values` checks year fields for years 0, 1970, and 2038 in non-localized, French localized, and Japanese localized modes, including era-based output on platforms that support it. `test_padding` verifies century/year padding for negative and extended years. `test` then validates rejected specifier types and malformed format diagnostics.

## Dependencies

Dependencies include `<chrono>`, `<format>`, `<locale>`, `formatter_tests.h`, `make_string.h`, `platform_support.h`, `string_literal.h`, and `test_macros.h`. The test requires French and Japanese UTF-8 locales and carries branches for Apple, Windows, FreeBSD, AIX, glibc-era behavior, and generic POSIX-like platforms.

## Integration Points

This file contributes the year-only coverage for libc++'s chrono formatter implementation. Its behavior feeds into composite tests for `year_month`, `year_month_day`, and related types, which reuse the same `%C`, `%y`, `%Y`, and alternative era semantics after decomposing the calendar object.

## Risks

Japanese era output is fragile because locale data and real-world era definitions change; the source notes that the 2038 Reiwa expectation would fail if the era ended before then. Year zero and invalid boundary values expose platform differences in `strftime`-style alternate era behavior. Padding of negative years is also a common edge case.

## Test/Build Signals

The test is unsupported for C++03 through C++17, without localization, and with `GCC-ALWAYS_INLINE-FIXME`. It is expected to fail when floating-point `to_chars` is missing and requires `locale.fr_FR.UTF-8` and `locale.ja_JP.UTF-8`. A pass indicates correct year formatter support, locale-era integration, boundary validation, and parser diagnostics.
