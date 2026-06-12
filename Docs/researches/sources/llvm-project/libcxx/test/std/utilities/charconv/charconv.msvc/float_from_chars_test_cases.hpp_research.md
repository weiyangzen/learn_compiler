# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/float_from_chars_test_cases.hpp

## Purpose

This header supplies `std::from_chars` parsing test data for `float`. It targets exact rounding boundaries, half-ulp subnormal behavior, and exponent overflow/underflow reporting. Unlike the larger `to_chars` precision tables, this file is compact and focused on historically fragile parser behaviors.

## Important APIs/Data Structures

- `FloatFromCharsTestCase float_from_chars_test_cases[]`: the exported parser test table.
- Each row has the practical shape `{const char* input, chars_format format, size_t parsed_length, errc expected_error, float expected_value}`.
- `chars_format::hex`, `chars_format::general`, and `chars_format::scientific` identify the accepted syntax for a row.
- `errc{}` marks successful parsing; `errc::result_out_of_range` marks overflow or underflow conditions.
- Exact expected results use hexadecimal float literals, `float_inf`, or `0.0f`.

## Control Flow

The header has no executable control flow. The including test driver reads each row, passes the input span and requested `chars_format` to `std::from_chars`, then validates:

- the returned pointer offset against the stored parsed length,
- the returned `errc`,
- and the resulting `float` value.

The data sequence first exercises hexadecimal and decimal values around float midpoints, including exact values, below-midpoint values, midpoint round-to-even cases, and above-midpoint values. It then checks a VSO-838635-inspired set of long scientific inputs around the half-ulp boundaries between zero, the minimum subnormal, and the next subnormal. The final section checks exponent out-of-range code paths, including very large positive exponents that produce infinity and very large negative exponents that produce zero.

## Dependencies

- `<charconv>` for `std::chars_format` and `std::from_chars` contracts in consumers.
- `<stddef.h>` for `size_t`-style length data.
- `<system_error>` for `std::errc`.
- The test harness must define `FloatFromCharsTestCase` and `float_inf`; those are not defined in this header.
- The file uses `using namespace std;`, so table entries use unqualified `chars_format` and `errc`.

## Integration Points

This table is consumed by the libc++ `charconv.msvc` floating-point parser tests. It complements the formatting tables by checking the inverse conversion path and error reporting. The rows encode both semantic results and parse-consumption lengths, so the integration point is not just numeric equality: the caller must validate pointer advancement and errors exactly.

## Risks

- Long decimal strings around subnormal boundaries are easy to shorten or alter accidentally; doing so can remove the intended half-ulp stress.
- The expected `errc::result_out_of_range` behavior reflects LWG-3081-related expectations for both overflow and underflow; parser changes that distinguish them differently could break these tests.
- Hex midpoint cases depend on round-to-even behavior at exact binary boundaries.
- The expected parsed lengths must stay synchronized with the literal text, especially for long split string literals.
- Some comments refer to historical MSVC bugs; removing the context would make failures harder to interpret.

## Test/Build Signals

Passing consumers should show correct `std::from_chars` handling for float midpoint rounding, subnormal underflow boundaries, infinity-producing overflow, zero-producing underflow, returned pointer offsets, and `errc` values. Build failures would indicate missing definitions from the local harness; runtime test failures would usually isolate parser rounding or range-reporting regressions.

