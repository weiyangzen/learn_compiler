# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/floating_point_test_cases.hpp

## Purpose

This header provides decimal-to-binary floating parsing fixtures for the MSVC-derived `<charconv>` tests. It records decimal strings that must parse to exact `float` or `double` bit patterns, emphasizing historically difficult rounding cases.

## Important APIs/Data Structures

The file defines `constexpr std::pair<const char*, std::uint64_t> floating_point_test_cases_double[]` and a corresponding `float` table later in the file. The first element is the input string; the second is the expected IEEE-754 representation consumed through `_Bit_cast`.

## Control Flow

The header is passive data. When floating-point `from_chars` support is enabled, `test.cpp` loops over the double and float tables, calls `std::from_chars` with `chars_format::general`, and compares the parsed object bit-for-bit against the stored integer representation.

## Dependencies

The only direct dependencies are `<stdint.h>` and `<utility>`. The interpretation of the bit patterns depends on `test.cpp`'s `_Bit_cast` helper, IEEE-754 `float`/`double` layout, and libc++'s floating `from_chars` implementation.

## Integration Points

This file integrates into `all_floating_tests()` in `charconv.msvc/test.cpp`. It extends the targeted `*_from_chars_test_cases.hpp` fixtures with exact representability, denormal, normal-boundary, DBL_MAX, and Exploring Binary regression inputs.

## Risks

The very long decimal strings are intentional precision tests; truncating them changes the rounding problem. The expected bit patterns are platform assumptions, so non-IEEE targets or altered floating parsing backends may produce build/test incompatibilities.

## Test/Build Signals

Passing `test.pass.cpp` with `TEST_HAS_FROM_CHARS_FLOATING_POINT` enabled indicates these decimal strings round to the expected bit patterns. Assertion failures in `test_from_chars` point to wrong parse endpoint, wrong `errc`, or wrong binary result.
