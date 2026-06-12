# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_scientific_precision_to_chars_test_cases_1.hpp

## Purpose

This header is a data-only libc++ conformance fixture for `std::to_chars` with `double`, `chars_format::scientific`, and explicit precision. It is the first split table of double scientific precision cases in the MSVC-derived charconv test corpus.

The file combines basic special-value coverage with a large set of Ryu printf-derived cases. Its main purpose is to verify exact decimal scientific formatting for doubles at requested precisions, including long expansions, IEEE-754 boundaries, round-to-even behavior, carry propagation, exponent normalization, decimal point emission, and historical UCRT trouble cases.

## Important APIs and Data Structures

- `inline constexpr DoublePrecisionToCharsTestCase double_scientific_precision_to_chars_test_cases_1[]`: the exported table consumed by the test driver.
- `DoublePrecisionToCharsTestCase`: declared in local `test.hpp`; each aggregate row contains a `double`, a `std::chars_format`, an integer precision, and the expected output string.
- `std::chars_format::scientific`: the selected format for every entry.
- `double_inf`, `double_nan`, and `double_nan_payload`: local harness constants used for non-finite scientific-format cases.

The file also preserves source provenance in comments. It says the cases are derived from Ulf Adams' Ryu repository and points maintainers to `xcharconv_ryu.h` and `cgmanifest.json` for the exact upstream commit synchronization.

## Control Flow

There is no local executable control flow. The including test driver iterates `double_scientific_precision_to_chars_test_cases_1` and compares each `std::to_chars` precision result with the expected string.

The table is structured into named behavioral blocks:

- Basic special cases for zero, negative zero, infinities, NaNs, and a representative ordinary value.
- Ryu `D2expTest Basic`, including a high-exponent value with many requested digits.
- Zero formatting at precisions from `4` down to `0`.
- Minimum subnormal, maximum finite, maximum subnormal, and minimum normal double expansions with hundreds of digits.
- Round-to-even cases for fractional values and integer-adjacent values such as `2.5` and `3.5`.
- Non-round-to-even scenarios around values slightly below or above decimal halfway points.
- Additional rounding tests across one- and zero-digit precision.
- Varying precision for `1729.142857142857`, descending from high precision to `0`.
- Negative precision behavior for scientific formatting, where negative precision entries request six digits after the decimal point in this fixture.
- Carrying cases that force decimal digit propagation and exponent increments, such as `9.9999` rounding to `1.000e+01`.
- Exponent width and sign cases around two-digit, three-digit, and normalized rounded exponents.
- Decimal point emission checks at precision `0` versus precision `1`.
- Historical UCRT rounding problem cases, including large hexadecimal floating literals and high-precision expected outputs.

## Dependencies

- `<charconv>` supplies `std::chars_format`.
- `"test.hpp"` supplies `DoublePrecisionToCharsTestCase` and special-value constants.
- `using namespace std;` allows unqualified `chars_format::scientific` in the initializer list.
- The include guard `DOUBLE_SCIENTIFIC_PRECISION_TO_CHARS_TEST_CASES_1_HPP` prevents duplicate inclusion.
- The license and provenance block depends procedurally on keeping Ryu-derived metadata synchronized with `cgmanifest.json`, though this header does not enforce that mechanically.

## Integration Points

The header is included by the charconv.msvc test driver alongside the other split double scientific precision tables. It contributes one segment of a larger precision-format suite, reducing the size of any single generated or maintained header while preserving a single test-driver integration path.

The expected strings are direct integration contracts for libc++'s floating `to_chars` implementation. They also serve as regression coverage against behavior from MSVC's STL and Ryu printf-derived algorithms, especially where decimal formatting requires many digits or difficult rounding decisions.

## Risks

- The enormous expected strings for subnormal and maximum finite values are brittle by design. Any accidental digit edit, missing string literal segment, or line wrapping mistake changes the exact expected output.
- Negative precision semantics are format-specific in this corpus: this scientific table expects six digits after the decimal point, unlike the hex table's full-precision negative cases. Test harness changes must preserve that distinction.
- Non-finite expected spellings such as `-nan(ind)` can be implementation-sensitive and may differ from other standard library conventions.
- Rounding and carry cases are sensitive to tie-breaking, decimal exponent adjustment, and correct treatment of trailing digits. A one-digit algorithmic error can cascade into different mantissa and exponent strings.
- The provenance comments imply a maintenance obligation: when regenerating from Ryu, the Ryu commit recorded elsewhere should stay aligned with these cases.
- Very high precision requests exercise buffer sizing in the including test harness and implementation; insufficient output buffer assumptions would be exposed by this table.

## Test and Build Signals

- Passing use of this fixture signals exact scientific precision formatting for a broad set of double edge cases, including very long conversions and difficult rounding scenarios.
- Test failures are likely to appear as exact-string mismatches in the including charconv.msvc driver, tied to one row's value, precision, and expected output.
- Compile-time failures would most likely indicate missing `test.hpp` definitions, unavailable `<charconv>` support, unsupported inline variables, or malformed adjacent string-literal concatenation.
- The file has no standalone executable entry point. Its build and test signal exists only through the surrounding libc++ charconv test target that includes this header and iterates the array.
