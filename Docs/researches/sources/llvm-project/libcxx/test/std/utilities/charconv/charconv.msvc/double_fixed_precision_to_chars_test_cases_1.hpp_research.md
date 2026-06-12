# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_fixed_precision_to_chars_test_cases_1.hpp

## Purpose
This header provides a fixture array of double fixed-precision `std::to_chars` expected outputs. The cases are derived from Ryu/MSVC coverage and stress special values, extreme magnitudes, precision variation, tie rounding, carry propagation, negative precision behavior, and regressions.

## Important APIs/Data Structures
The key data structure is `inline constexpr DoublePrecisionToCharsTestCase double_fixed_precision_to_chars_test_cases_1[]`. Each entry contains a `double`, `chars_format::fixed`, a precision integer, and the expected output string. It uses constants such as `double_inf`, `double_nan`, and `double_nan_payload` from `test.hpp`.

## Control Flow
This header has no executable control flow. It declares a guarded inline constexpr array consumed by the MSVC charconv test harness. The harness iterates the array and compares `to_chars` output against the expected string for each case.

## Dependencies
The header includes `<charconv>` and `"test.hpp"`, uses `std::chars_format`, and imports `std` with `using namespace std`. It has a conventional include guard.

## Integration Points
It integrates with `sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/test.pass.cpp` and related MSVC-derived fixtures. The comments require keeping metadata in `cgmanifest.json` synchronized with the upstream Ryu commit.

## Risks
The expected strings are long and exact; accidental edits are hard to review and can silently change coverage intent. Negative precision maps to six digits in this harness, which is a fixture-specific convention that consumers must preserve.

## Test/Build Signals
This header is not compiled alone. Build signal comes from the including charconv MSVC test passing all array entries without buffer, formatting, or rounding mismatches.
