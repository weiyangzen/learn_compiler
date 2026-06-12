# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/cases.h

## Purpose
This header provides shared complex-number test cases and helper classification/comparison utilities for libc++ complex tests. It centralizes edge-case inputs involving signs of zero, large/small magnitudes, infinities, and NaNs.

## Important APIs/Data Structures
The main data structure is `TEST_CONSTEXPR_CXX20 const std::complex<double> testcases[]`, a large table of complex values spanning quadrants, signed zero axes, finite values, infinities, and NaNs. The enum `{zero, non_zero, inf, NaN, non_zero_nan}` defines classification categories. Helpers include `test_isinf`, `test_isnan`, `classify(std::complex<T>)`, `classify(double)`, and overloaded `is_about` functions.

## Control Flow
There is no `main`; this header is included by other tests. The `classify` function checks for zero, infinite real/imaginary parts, both-NaN values, one-NaN-with-zero cases, one-NaN-with-nonzero cases, and finite nonzero values. `is_about` asserts relative closeness with precision thresholds for float, double, and long double.

## Dependencies
The header includes `<cassert>`, `<complex>`, `<type_traits>`, and `test_macros.h`. It uses `std::numeric_limits`, `std::isinf`, `std::isnan`, `std::abs`, and SFINAE constraints.

## Integration Points
This file is a reusable fixture for libc++ `std::complex` conformance tests. Its include guard is `CASES_H`.

## Risks
Relative comparison `(x-y)/(x+y)` can be sensitive near cancellation, so callers must use it where appropriate. Signed-zero and NaN classification semantics are subtle and must match the consuming tests' expectations.

## Test/Build Signals
The header itself compiles as part of downstream tests. Failures usually surface through complex algorithm tests that consume `testcases`, `classify`, or `is_about`.
