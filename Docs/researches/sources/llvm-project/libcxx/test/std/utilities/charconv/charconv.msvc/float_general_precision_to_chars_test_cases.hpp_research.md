# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/float_general_precision_to_chars_test_cases.hpp

## Purpose

This header supplies general-format `std::to_chars` precision test data for `float`. It verifies the C-style general-format selection rule: after trial scientific formatting, choose fixed notation when `P > X >= -4`; otherwise choose scientific notation, then remove trailing fractional zeros and a now-unneeded decimal point.

The table is a dense conformance map for `chars_format::general`, including special values, boundary floats, varying precision, notation transitions, rounding that changes the scientific exponent, trimming behavior, and large-precision lookup-table stress.

## Important APIs/Data Structures

- `FloatPrecisionToCharsTestCase float_general_precision_to_chars_test_cases[]`: the exported table.
- Each row has the practical shape `{float value, chars_format::general, int precision, const char* expected}`.
- `chars_format::general` from `<charconv>` is the format under test.
- `FloatPrecisionToCharsTestCase`, `float_inf`, `float_nan`, and `float_nan_payload` come from `"test.hpp"`.
- The file uses exact hexadecimal float literals to isolate formatting behavior from decimal-literal parsing.

## Control Flow

There is no executable control flow in the file. The including test driver iterates the array, calls the precision overload of `std::to_chars` with `chars_format::general`, and compares the exact byte output with the expected string.

The table itself is ordered around control decisions that a general formatter must make:

- special values and signed zero,
- exact corner values at subnormal, normal, and maximum finite boundaries,
- maximum-length output in both scientific and fixed notation,
- negative precision treated as `P == 6` and zero precision treated as `P == 1`,
- fixed/scientific selection for different scientific exponents,
- trimming of trailing zeros and decimal points,
- large precision values that should stay within lookup-table bounds,
- notation transition boundaries around `X == -5`, `X == -4`, and `X == P`,
- cases where rounding changes `X` and therefore changes which notation should be selected,
- broad transition coverage for selected precision values.

## Dependencies

- Standard `<charconv>` for format tags and the `to_chars` contract used by consumers.
- Local `"test.hpp"` for the test-case structure and special float constants.
- The semantic rule is documented in comments quoting C11 `fprintf` behavior, which is used as the reference for general-format choice and trimming.
- `using namespace std;` permits unqualified `chars_format`.

## Integration Points

This header plugs into the same libc++ `charconv.msvc` precision-to-chars harness as the fixed, scientific, and hex precision tables. It is especially important for integration with code that implements general formatting by delegating to fixed or scientific formatting after deciding the notation, because these rows verify that the decision accounts for rounding and precision rules.

## Risks

- General-format behavior is decision-heavy: a formatter can produce correct fixed and scientific strings individually but still fail by choosing the wrong notation.
- Rounding can change the scientific exponent `X`; the comments explicitly call out cases where trial formatting precision affects the final notation.
- Trimming is part of the expected output, so preserving mathematically equivalent strings with extra zeros or decimal points would still fail.
- Negative and zero precision handling is special and easy to misinterpret.
- Large precision cases may expose table-bound or buffer-size assumptions in formatter implementations.
- NaN spelling follows the same MSVC-style expectations as the related tables, including negative NaN variants.

## Test/Build Signals

Passing tests using this header indicate that `float` general precision formatting chooses fixed versus scientific notation correctly, applies round-to-even behavior, trims output, handles precision edge cases, and formats IEEE-754 boundary values exactly. Failures should be inspected for whether the generated numeric digits are wrong, the notation decision is wrong, or only the trimming/sign/special-value spelling differs.

