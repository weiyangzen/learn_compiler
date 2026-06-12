# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.to.chars/integral.pass.cpp

## Purpose

This test validates integral `std::to_chars` for decimal and arbitrary bases, including signed, unsigned, and 128-bit integer support where available. It also exercises C++23 constexpr evaluation.

## Important APIs/Data Structures

The tested API is `constexpr to_chars_result to_chars(char*, char*, Integral, int base = 10)`. Local helpers `make_u128` and `make_i128` build large `__int128` values. Template drivers such as `test_basics` and `test_signed` inherit from `to_chars_test_base<T>`.

## Control Flow

The test drivers call helper `test` and `test_value` with known spellings, values with each decimal digit length, powers of ten, min/max values, and bases 2 through 36. The shared helper validates output, pointer, and error-code behavior.

## Dependencies

It includes `<charconv>`, `<cstdint>`, `<system_error>`, `test_macros.h`, and `charconv_test_helpers.h`. Lit raises constexpr step/operation limits because the constexpr suite is large.

## Integration Points

This is the main libc++ positive test for integral `to_chars`, complementing the MSVC imported suite and the bool negative verify test. It exercises implementation paths in `__charconv/to_chars_integral`.

## Risks

Decimal algorithms often branch by digit count, so coverage must include every length boundary. Base conversion must preserve lowercase digits and correct signs. Large 128-bit values can expose overflow or buffer-length mistakes.

## Test/Build Signals

Passing runtime assertions and `TEST_CONSTEXPR_CXX23` checks indicate correct output and constexpr support. Lit excludes older language modes and a GCC always-inline issue.
