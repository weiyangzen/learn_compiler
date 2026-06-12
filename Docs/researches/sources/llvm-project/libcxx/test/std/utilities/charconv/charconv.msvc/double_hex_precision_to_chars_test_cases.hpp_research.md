# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_hex_precision_to_chars_test_cases.hpp

## Purpose

This header is a data-only libc++ conformance test fixture for `std::to_chars` with `double`, `chars_format::hex`, and explicit precision. It defines the expected output strings for hexadecimal floating-point formatting across ordinary values, signed zero, infinities, NaNs, subnormal and normal limits, exponent widths, precision truncation, and rounding behavior.

The file is focused on precision overload behavior rather than shortest-round-trip formatting. Its comments explicitly call out that negative precision requests full precision for the hex format cases represented here.

## Important APIs and Data Structures

- `inline constexpr DoublePrecisionToCharsTestCase double_hex_precision_to_chars_test_cases[]`: the sole exported test-case table.
- `DoublePrecisionToCharsTestCase`: declared in the local `test.hpp` harness and used here as aggregate data with fields for the input `double`, `std::chars_format`, requested precision, and expected character sequence.
- `std::chars_format::hex`: the selected format for every entry.
- `double_inf`, `double_nan`, and `double_nan_payload`: local harness constants from `test.hpp` used to exercise non-finite formatting.

The expected strings intentionally omit a C-style `0x` prefix, matching `std::to_chars` hexadecimal floating output conventions. Exponents are written with `p` and explicit signs, such as `1.7290p+0`.

## Control Flow

The header contains no executable control flow. Runtime behavior comes from the including test driver iterating `double_hex_precision_to_chars_test_cases` and invoking the precision overload of `std::to_chars` for each row.

The table is organized by behavioral groups:

- Special values and sign handling for zero, infinity, NaN, and an ordinary finite value.
- Hexfloat limits: minimum subnormal, maximum subnormal, minimum normal, and maximum normal.
- Exponent formatting over negative, zero, and positive exponent magnitudes.
- Hex digit preservation for representative fractional hex digits.
- Varying precision from negative values through precision `16`.
- Rounding at every fractional hexit position.
- Tie and non-tie rounding decisions based on least significant bit, round bit, and trailing bits.
- Carry propagation within fractional hexits and into the leading hexit.
- Leading-hexit participation when precision is zero, including subnormal edge cases.

## Dependencies

- `<charconv>` supplies `std::chars_format`.
- `"test.hpp"` supplies `DoublePrecisionToCharsTestCase` and the special-value constants.
- The file uses `using namespace std;`, so entries refer to `chars_format::hex` without a `std::` qualifier.
- The include guard `DOUBLE_HEX_PRECISION_TO_CHARS_TEST_CASES_HPP` prevents duplicate definitions when included through the test harness.

## Integration Points

This header is included by the MSVC-derived libc++ charconv test driver in the same directory. The driver consumes the inline constexpr array as a shared fixture and checks that the library's `to_chars` result exactly matches the expected string for each `(value, format, precision)` combination.

The fixture integrates with the broader charconv.msvc data set by covering the double hexadecimal precision axis. Adjacent fixtures cover float hex precision, double general precision, double fixed precision, double scientific precision, and non-precision overloads.

## Risks

- Expected NaN spellings are implementation-sensitive. The table expects values such as `-nan(ind)` and `-nan`, so changes in non-finite formatting policy can break tests even if numeric formatting remains correct.
- Precision semantics differ from some decimal-format expectations: negative precision entries request full precision in this hex corpus. A harness or implementation change that normalizes negative precision differently would invalidate those rows.
- Rounding cases are exact-string checks. Small changes in tie-breaking, carry propagation, exponent adjustment, or subnormal normalization will produce visible regressions.
- Hexfloat maximum and subnormal boundary rows are sensitive to literal interpretation and IEEE-754 double assumptions.
- The inline array depends on being included in C++17-or-newer test builds where inline variables are supported.

## Test and Build Signals

- A passing test run indicates exact conformance for double hex precision formatting across edge values, rounding, carry propagation, and exponent printing represented by this table.
- Failures are expected to localize to the including charconv test driver, with mismatches identifying a specific input value, precision, format, and expected string.
- Since the file is header-only data, compile failures would most likely indicate missing `test.hpp` definitions, an unavailable `<charconv>` API, unsupported inline variables, or malformed aggregate initialization.
- There are no standalone build commands or tests in this file; its signal is produced only when the surrounding libc++ charconv.msvc test target includes and iterates the array.
