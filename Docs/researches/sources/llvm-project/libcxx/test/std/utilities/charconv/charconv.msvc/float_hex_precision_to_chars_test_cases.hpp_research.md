# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/float_hex_precision_to_chars_test_cases.hpp

## Purpose

This header supplies hexadecimal-format `std::to_chars` precision test data for `float`. It focuses on exact hexfloat spelling, exponent formatting, fractional hex digit precision, round-to-even decisions, and carry propagation.

## Important APIs/Data Structures

- `FloatPrecisionToCharsTestCase float_hex_precision_to_chars_test_cases[]`: the exported table.
- Each row has the practical shape `{float value, chars_format::hex, int precision, const char* expected}`.
- `chars_format::hex` from `<charconv>` is the format under test.
- `FloatPrecisionToCharsTestCase`, `float_inf`, `float_nan`, and `float_nan_payload` come from `"test.hpp"`.
- Hex float literals are used throughout, matching the expected output domain and avoiding decimal conversion ambiguity.

## Control Flow

The header has no runtime control flow. A consuming test iterates the array and verifies that `std::to_chars` emits the expected hex significand, precision padding or truncation, exponent, sign, and special-value spelling.

The table is structured around formatter behaviors:

- special values, negative zero, and a normal value,
- min/max subnormal, min normal, and max normal hexfloat corner cases,
- exponent width/sign cases from negative through positive exponents,
- representative hexadecimal fractional digits,
- varying precision where negative precision requests full precision rather than shortest round-trip,
- rounding at each fractional position,
- all combinations of least significant bit, round bit, and trailing bits,
- carry propagation within the fraction and into the leading hex digit,
- rounding decisions where the leading hex digit participates.

## Dependencies

- `<charconv>` for `chars_format::hex`.
- Local `"test.hpp"` for the table type and special float constants.
- The file uses `using namespace std;`.
- Consumers must implement or test the precision overload of `to_chars` for floating hex format.

## Integration Points

This header is part of the `charconv.msvc` float precision formatting test family. It tests the hexadecimal path independently from decimal Ryu-derived paths, making it useful for implementations with separate hex formatting logic. The exact expected strings include no `0x` prefix, matching the C++ `to_chars` hex formatting convention.

## Risks

- Negative precision has a format-specific meaning here: full precision, not shortest round-trip and not the six-digit decimal default used elsewhere.
- Rounding can carry into the leading hexit, changing strings such as max normal precision reductions into `2.00000p+127`.
- Subnormal leading-hexit rounding is subtle because values below `1p-126` can round to `0p-126` or `1p-126` depending on precision and trailing bits.
- Expected exponent signs and zero precision spellings are exact; harmless-looking formatting normalization can fail tests.
- NaN spelling remains platform-sensitive through local test constants and expected strings.

## Test/Build Signals

Passing consumers demonstrate correct float hex `to_chars` precision formatting, including exact exponent spelling, fractional hex digit padding, round-to-even decisions, carry propagation, special values, and subnormal handling. Failures usually identify a localized hex-format algorithm issue rather than a decimal conversion problem.

