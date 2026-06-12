# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_to_chars_test_cases.hpp

## Purpose

This header supplies the shared double-precision `std::to_chars` golden data for the libc++ `charconv.msvc` tests. It is a data-only fixture: including tests iterate the `double_to_chars_test_cases` array and compare actual double-to-string output against the expected spelling for each value and `chars_format`.

The cases are derived from Ulf Adams' Ryu test corpus, with Microsoft-specific additions and expected strings. The file explicitly notes that the Ryu commit recorded in `cgmanifest.json` should stay synchronized with the source commit referenced by the charconv implementation.

## Important APIs/Data Structures

- `inline constexpr DoubleToCharsTestCase double_to_chars_test_cases[]`: the only exported object in this header. Each entry has three fields: a `double` input, a `std::chars_format` selector, and the expected character sequence.
- `DoubleToCharsTestCase`: declared by the local `test.hpp` harness. This file depends on it but does not define it.
- `std::chars_format`: imported from `<charconv>` and used in five modes: `scientific`, `fixed`, `general`, `hex`, and default-constructed `chars_format{}` for the overload with no explicit format.
- Harness constants from `test.hpp`: `double_inf`, `double_nan`, and `double_nan_payload` provide portable special floating-point values for the table.
- Include guard `DOUBLE_TO_CHARS_TEST_CASES_HPP`: prevents multiple inclusion in test translation units.

## Control Flow

There is no executable control flow in this file. Its effective behavior comes from static initialization of a constexpr array that downstream tests consume.

The data is organized as a sequence of coverage blocks:

- Initial special-value and ordinary-value cases for scientific, fixed, general, plain, and hex formatting, including negative zero, infinities, NaNs, NaN payloads, and sign handling.
- Ryu-derived decimal shortest-round-trip cases such as subnormal transitions, min/max double values, trailing-zero trimming, regression values, pow5-like values, output-length boundaries, 32-bit chunking, min/max shifts, and small integers around `2^53`.
- Exponent-sweep cases that exercise scientific output across the double exponent range.
- Fixed-notation cases, including tiny values with many leading zeroes, huge values with many trailing zeroes, maximum finite double output, representable and non-representable powers of 10, adjustment behavior, mantissa-shift boundaries, and fallback paths for large integer formatting.
- Scientific rechecks of large fixed-notation boundary values to verify both Ryu zero-filling and Ryu trimming behavior.
- Switching cases for `chars_format::general`, following the C `printf`-style exponent threshold rule documented in the comments.
- Switching cases for the plain overload, where the shortest representation chooses fixed or scientific spelling with ties favoring fixed.
- Known Grisu2/dtoa regression inputs where shortest-round-trip output was previously rounded or shortened incorrectly.
- Hexfloat corner cases, exponent spellings, hexadecimal digit preservation, and trimming behavior.
- Exhaustive anomalous and almost-anomalous powers-of-two lists that validate the standard's shortest-round-trip and nearest-representation selection rule.

## Dependencies

- Standard library dependency: `<charconv>` for `std::chars_format`.
- Local test dependency: `"test.hpp"` for `DoubleToCharsTestCase` and special double constants.
- Floating literal semantics: the table relies on the compiler interpreting decimal and hexadecimal floating literals exactly according to C++ rules. Hex literals are used where precise bit patterns matter.
- Upstream corpus dependency: comments identify Ryu as the source for many cases, so updating the Ryu-derived implementation or manifest without reviewing this table can desynchronize expected coverage.

## Integration Points

This header is intended to be included by one or more libc++ tests in `charconv.msvc`. Those tests provide the loop that calls `std::to_chars`, selects the requested overload or format, and compares emitted bytes with each expected string.

Because the array is `inline constexpr`, multiple test translation units can include it without violating the one-definition rule. The use of `using namespace std;` lets the table spell `chars_format` unqualified, so consumers must include this header in a context where that namespace pollution is acceptable for test code.

The expected strings encode MSVC/libc++ test-suite conventions for edge cases, including spellings such as `-nan(ind)`, two-digit scientific exponents for small exponents, default-format selection, and hexfloat exponent syntax. These strings form the compatibility contract between the test fixture and the charconv implementation being exercised.

## Risks

- The file is large and repetitive, so hand edits are prone to introducing a literal/expected-string mismatch that still compiles.
- Expected output is sensitive to shortest-round-trip rules, tie-breaking, exponent padding, NaN spelling, and fixed-versus-scientific switching. Small implementation changes in `to_chars` can cause broad failures here even when parsed numeric values remain equivalent.
- Some literals intentionally depend on exact binary values or edge rounding. Rewriting hexadecimal literals as decimal, normalizing formatting, or passing through code generators that alter floating spellings can change the tested value.
- The default `chars_format{}` entries exercise a distinct overload contract from `chars_format::general`; treating those modes as interchangeable would miss regressions.
- The comments carry provenance and manifest synchronization requirements. Removing them would make it harder to audit whether the Ryu-derived cases still match the imported implementation.

## Test/Build Signals

- A basic compile signal is that any translation unit including this header accepts all `DoubleToCharsTestCase` initializers and can constant-initialize the inline array.
- Runtime success is measured by the including charconv tests: every entry should produce exactly the expected byte sequence from `std::to_chars` for the specified value and format.
- Failure clusters are diagnostically useful: special-value failures point at sign/NaN/inf handling; exponent-sweep failures point at exponent formatting; fixed huge-value failures point at Ryu zero-filling or large-integer fallback; general/plain failures point at format-switching thresholds; hex failures point at hexfloat normalization and trimming.
- I did not run the libc++ test suite for this report. The research was limited to the listed source file as requested.
