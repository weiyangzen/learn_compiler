# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_from_chars_test_cases.hpp

## Purpose

This header supplies a shared table of `double` parsing expectations for libc++ `std::from_chars` floating-point tests derived from the MSVC charconv test corpus. It is not an executable test by itself; it defines `inline constexpr DoubleFromCharsTestCase double_from_chars_test_cases[]` for a including test driver to iterate.

The cases focus on exact rounding behavior for decimal and hexadecimal floating-point input. They cover normal values, subnormal boundaries, zero-underflow, maximum finite doubles, overflow to infinity, long mantissas with delayed significant digits, and the `std::errc::result_out_of_range` behavior required for underflow and overflow. Several comment blocks tie the data to historical issues, including VSO-838635 for subnormal handling, VSO-852024 for round-to-nearest ties-to-even, VSO-733765 for exponent range handling, and LWG-3081 for distinguishing overflow from underflow through returned values.

## Important APIs and Data Structures

The central data structure is:

```cpp
inline constexpr DoubleFromCharsTestCase double_from_chars_test_cases[] = { ... };
```

Each initializer has the shape implied by this file:

```cpp
{input_text, chars_format, expected_parsed_length, expected_errc, expected_double}
```

Important fields and symbols used by the table:

- `std::chars_format`: selects `hex`, `general`, `scientific`, or `fixed` parsing mode for each input.
- `std::errc`: records whether parsing should succeed with `errc{}` or report `errc::result_out_of_range`.
- `DoubleFromCharsTestCase`: an externally provided test-case record type. This file assumes it is declared before inclusion.
- `double_inf`: an externally provided infinity sentinel used as the expected value for overflow cases.
- Hexadecimal floating literals such as `0x1.0000000000001p+0`, `0x0.0000000000001p-1022`, and `0x1.fffffffffffffp+1023`: these encode expected IEEE-754 binary64 results exactly.

The file has include guards and includes `<charconv>`, `<stddef.h>`, and `<system_error>`. It also uses `using namespace std;`, making the table entries shorter but coupling the header to standard-library names in the global lookup context of any including test.

## Control Flow

There is no runtime control flow in this header. Its behavioral flow is data-driven:

1. An including test translation unit provides `DoubleFromCharsTestCase` and `double_inf`.
2. The header defines the `double_from_chars_test_cases` array at namespace scope.
3. The test driver can iterate the array, call `std::from_chars` with each string and `chars_format`, and compare the returned pointer offset, error code, and parsed `double` to the expected fields.

The data itself is organized into logical blocks:

- Initial short hex cases check exact, below-midpoint, midpoint, and above-midpoint rounding around adjacent double values.
- Decimal `general` cases near `1.0` exercise binary64 tie points and ties-to-even decisions.
- A known nondeterministic-conversion case checks a hex subnormal input.
- VSO-838635 cases use very long scientific strings near multiples of `2^-1075`, checking the boundary between zero, minimum subnormal, and nearby subnormals.
- VSO-852024 cases check round-to-nearest ties-to-even for fixed decimal inputs across exponents `-1022`, `-33`, `0`, `33`, `77`, and `1023`, including long strings where decisive digits occur after many zeros.
- Hexfloat VSO-852024 cases mirror delayed-digit rounding pressure in `chars_format::hex`.
- Final exponent-range cases exercise overflow and underflow paths for scientific and hex input.

## Dependencies

Direct standard-library dependencies:

- `<charconv>` for `std::chars_format`.
- `<system_error>` for `std::errc`.
- `<stddef.h>` is included for C size definitions, although this header does not visibly use `size_t` directly in its own declarations.

Implicit test-harness dependencies:

- A declaration of `DoubleFromCharsTestCase` must be visible before this header is included.
- A definition or declaration of `double_inf` must be visible before this header is included.
- The including test must know how to interpret the expected length field. In this file the field is an integer count of characters that should be consumed from the input string.

The header depends on compiler support for C++17-style inline variables and hexadecimal floating literals.

## Integration Points

This file integrates with libc++ charconv conformance tests under `libcxx/test/std/utilities/charconv/charconv.msvc`. Its only exported artifact is the `double_from_chars_test_cases` array, which is likely paired with a generic test driver that handles different floating-point types and case tables.

The integration contract is strict:

- The test driver must pass the listed `chars_format` to `std::from_chars`; parsing the same string in a different mode would change expected consumption and value.
- The driver must compare the returned pointer against the listed character count, including cases where long inputs contain trailing decisive digits.
- The driver must preserve the standard `from_chars` rule that `result_out_of_range` still has distinct expected output values in the test model: zero for underflow and infinity for overflow.
- Because this is an `inline constexpr` array in a header, it can be included in multiple translation units without violating the one-definition rule.

## Risks

The largest maintenance risk is accidental corruption of long numeric literals. Many expected results depend on a single trailing digit after hundreds or thousands of zeros, so formatting, wrapping, or generator mistakes can silently change the tested boundary.

The table assumes exact IEEE-754 binary64 behavior and compiler acceptance of exact hexadecimal floating literals. Any nonstandard floating environment or target with different `double` semantics would make the expected values invalid.

The header-level `using namespace std;` is convenient for tests but broadens namespace exposure for includers. In a test-only header this is probably intentional, but moving the file into production-style code would be risky.

The externally defined `DoubleFromCharsTestCase` and `double_inf` are not self-documenting here. If their field order or meaning changes, this table can still compile while testing the wrong expectations.

`errc::result_out_of_range` expectations are subtle. Some underflow-to-zero cases expect `result_out_of_range`, while nearby subnormal results expect success. Changing charconv implementation policy around underflow reporting could cause broad failures even when parsed numeric values look plausible.

## Test and Build Signals

Build signal is mainly compile-time inclusion: the header should compile only when included after the test case type and infinity helper are declared. Syntax errors are likely to come from malformed long string literal concatenations, missing commas in initializer entries, or unavailable `chars_format`/`errc` names.

Runtime test signal comes from iterating all 143 case entries through `std::from_chars` for `double`. High-value failure signatures include:

- Wrong returned pointer offset for long inputs, indicating premature stop or incorrect exponent/fraction scanning.
- `errc{}` versus `errc::result_out_of_range` mismatches near subnormal zero and overflow boundaries.
- One-ULP value errors at midpoint cases, indicating incorrect ties-to-even handling.
- Incorrect treatment of delayed nonzero digits after long runs of zeros, indicating insufficient precision tracking in decimal or hex conversion.
- Incorrect infinity or zero expected values for exponent-out-of-range cases, indicating failure of overflow/underflow path separation.

No standalone test command is encoded in this header. It is validated through the libc++ charconv test suite that includes this case table.
