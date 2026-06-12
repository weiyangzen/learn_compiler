# Research: sources/llvm-project/flang-rt/unittests/Runtime/Complex.cpp

## Purpose
Tests runtime complex exponentiation helpers for single and double precision with 32-bit and 64-bit integer exponents.

## Important APIs/data structures
Declares external C entry points `RTNAME(cpowi)`, `RTNAME(zpowi)`, `RTNAME(cpowk)`, and `RTNAME(zpowk)`. Defines C complex bridge types for non-MSVC and struct fallbacks for MSVC, wrappers returning `std::complex`, and GoogleMock matchers for approximate complex equality.

## Control flow
Each test calls the corresponding runtime power helper with positive, zero, negative, and minimum integer exponents. Expected values are compared component-wise using float exact matcher or double near matcher.

## Dependencies
Depends on GoogleMock/GTest matchers, Fortran entry-name macros, Fortran constants, C++ complex support, C99 `_Complex` where available, and MSVC-compatible fallback layout.

## Integration points
Included in `RuntimeTests`; verifies ABI-level complex power entry points used by lowered exponentiation expressions.

## Risks
The wrappers reinterpret between C and C++ complex representations, relying on compatible layout. Floating-point tolerance is intentionally loose for double but exact for float expected values.

## Test/build signals
Failures point to exponentiation algorithm, ABI layout, negative exponent, or integer-min edge-case regressions.
