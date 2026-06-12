# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/float_scientific_precision_to_chars_test_cases.hpp

## Purpose

This header supplies scientific-format `std::to_chars` precision test data for `float`. It is a pure `inline constexpr` table of expected `chars_format::scientific` outputs, with extensive Ryu-derived coverage for zeros, powers of ten, boundary floats, rounding, carry propagation, exponent formatting, decimal point emission, all binary exponents, and maximum-mantissa cases.

## Important APIs/Data Structures

- `FloatPrecisionToCharsTestCase float_scientific_precision_to_chars_test_cases[]`: the exported table.
- Each row has the practical shape `{float value, chars_format::scientific, int precision, const char* expected}`.
- `chars_format::scientific` from `<charconv>` is the format under test.
- `FloatPrecisionToCharsTestCase`, `float_inf`, `float_nan`, and `float_nan_payload` come from `"test.hpp"`.
- Exact hexadecimal float literals identify IEEE-754 corner cases and generated binary-exponent scenarios.

## Control Flow

This header contains no executable control flow. The consuming test harness iterates the table, calls the precision overload of `std::to_chars` using scientific format, and compares the exact expected output.

The data sections exercise:

- special values, negative zero, and a normal decimal value,
- scientific zero formatting across precision values,
- min subnormal, max subnormal, min normal, and max normal,
- every in-range power of ten,
- round-to-even and non-round-to-even cases,
- varying precision, including negative precision treated as six digits,
- carry propagation through decimal digits,
- exponent spelling behavior,
- all binary exponents with generated mantissas,
- decimal point code paths,
- maximum mantissas that generate the most digits for each exponent.

## Dependencies

- `<charconv>` for `std::chars_format`.
- Local `"test.hpp"` for the test-case type and special float constants.
- Ryu-derived expected data, with comments requiring synchronization against the recorded Ryu commit in related metadata.
- `using namespace std;` for unqualified `chars_format`.

## Integration Points

This table integrates with the libc++ `charconv.msvc` precision-to-chars test harness alongside the fixed, general, and hex tables. It validates the scientific decimal conversion path specifically, including exponent formatting conventions such as `e+00` for zero exponent and fixed-width small exponents.

## Risks

- Many expected strings are long exact decimal expansions; accidental digit edits can invalidate precise conversion coverage.
- Generated Ryu sections should stay synchronized with the upstream commit and any generation metadata.
- Scientific exponent formatting is part of the contract; changes in plus signs, zero padding, or exponent width can cause failures.
- Negative precision behavior follows decimal printf-style six-digit behavior, which differs from the hex table.
- Carrying and round-to-even cases can alter both significand digits and exponent, so expected outputs should be edited only with a trusted generator or clear derivation.
- Special NaN spellings include MSVC-specific expectations for negative NaNs and payloads.

## Test/Build Signals

Passing tests using this header indicate correct float scientific precision `to_chars` behavior for signs, special values, precision padding, rounding, carry propagation, exponent formatting, powers of ten, subnormals, normals, and maximum finite values. Build failures point to missing local harness definitions; runtime failures usually identify decimal formatting regressions or expected-data drift.

