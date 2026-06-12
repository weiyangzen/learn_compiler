# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter.weekday_index.pass.cpp

## Purpose

This test validates `std::formatter<std::chrono::weekday_indexed, charT>` as documented in the file comment for the `chrono::weekday_index` formatter. It covers default `weekday[index]` formatting, valid and invalid weekday/index combinations, localized weekday fields, invalid weekday handling, and parser/type diagnostics.

## Important APIs/Data Structures

- `std::chrono::weekday_indexed` combines `std::chrono::weekday` with an index value.
- The test constructs values using `std::chrono::weekday_indexed{std::chrono::weekday(n), index}`.
- Formatter helpers `check`, `check_exception`, and `check_invalid_types` provide success, error, and invalid-specifier assertions.
- Format specifiers under test are the weekday-oriented `%u`, `%Ou`, `%w`, `%Ow`, `%a`, and `%A`.

## Control Flow

`test_no_chrono_specs` checks default output for valid and invalid weekday/index combinations, including invalid weekdays 8, 127, and 255 and invalid indices 0, 6, and 255. `test_valid_values` formats weekday-indexed values across C, French global, and Japanese supplied locales. `test_invalid_values` verifies that weekday-name conversions throw when the weekday is invalid, then separately tests numeric weekday conversions for invalid weekdays and name conversions for valid weekdays with invalid indices. `test` aggregates these checks and adds parser error and precision rejection coverage.

## Dependencies

The file uses the same chrono formatter harness as neighboring tests: `<chrono>`, `<format>`, `<locale>`, `formatter_tests.h`, `make_string.h`, `platform_support.h`, and `test_macros.h`. It requires French and Japanese UTF-8 locales. OS-specific branches handle invalid weekday numeric output and Japanese alternative-number formatting.

## Integration Points

This test integrates with libc++'s `std/time/time.syn` formatter suite and validates behavior shared with `weekday` plus the additional default-format representation for the index portion. It also ensures that chrono field specifiers use the weekday component and do not incorrectly reject otherwise format-independent invalid index values.

## Risks

The invalid index and invalid weekday cases are easy to conflate: weekday-name formatting must validate weekday, while weekday numeric fields have platform-specific behavior for invalid values, and the index does not always matter. Locale output for Japanese alternate digits differs by platform. The MSVC expected failure indicates unresolved behavior on that toolchain.

## Test/Build Signals

Lit marks this test unsupported before C++20, without localization, and for `GCC-ALWAYS_INLINE-FIXME`. It is `XFAIL` when floating-point `to_chars` is missing and on MSVC. Required features are `locale.fr_FR.UTF-8` and `locale.ja_JP.UTF-8`. Passing indicates formatter support for `weekday_indexed` default formatting, localized weekday fields, invalid state reporting, and chrono format parser diagnostics.
