# Research: sources/llvm-project/libcxx/test/support/fp_compare.h

## Purpose
Provides reusable floating-point comparison helpers based on absolute and relative error, with percent-based convenience conversion.

## Important APIs/data structures
`fptest_close<T>(val, expected, eps)` checks whether two floating-point values are close under a nonnegative epsilon. `fptest_close_pct<T>(val, expected, percent)` derives epsilon from a percentage of the larger absolute magnitude and delegates to `fptest_close`.

## Control flow
`fptest_close` asserts nonnegative epsilon, handles exact-zero epsilon and zero-valued operands specially, then requires both absolute difference and relative difference against `val` to be below epsilon. `fptest_close_pct` computes the scaled epsilon first.

## Dependencies
Uses `<algorithm>`, `<cassert>`, `<cmath>`, and `test_macros.h`.

## Integration points
Used by numeric tests where floating results need tolerant comparisons that account for both absolute and relative error.

## Risks
The relative check divides by `abs(val)`, so the asymmetry between `val` and `expected` matters outside the explicit zero cases. It does not handle NaN or infinity specially.

## Test/build signals
Failed comparisons return false for caller assertions. Assertion failures indicate invalid negative tolerance input.
