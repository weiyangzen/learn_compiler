# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/16_laguerre/check_nan.cc

## Purpose
This runtime test ensures the Laguerre polynomial APIs propagate NaN inputs correctly for a representative degree `n = 2`.

## Important APIs/Data Structures
- `std::laguerre`, `std::laguerref`, `std::laguerrel`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- Local degree `unsigned int n = 2`
- `VERIFY`

## Control Flow
`test01()` builds NaN values for each floating type, evaluates all overload forms using the same degree, and verifies that each result is NaN. `main()` calls the test.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- `dg-do run { target c++11 }`
- `dg-require-c-std ""`, `dg-add-options ieee`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file supplies domain-behavior coverage for the Laguerre family and complements both compile-only API checks and the table-driven correctness test.

## Risks
- Only one polynomial degree is exercised.
- No checks for infinities, zeros, or invalid-order semantics.

## Test/Build Signals
- Expected action: successful execution with all `VERIFY(std::isnan(...))` checks passing.
- Failure indicates broken NaN propagation in at least one overload path.
