# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/17_legendre/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for the Legendre polynomial family at order `l = 2`.

## Important APIs/Data Structures
- `std::legendre`, `std::legendref`, `std::legendrel`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- Local order `unsigned int l = 2`
- `VERIFY`

## Control Flow
`test01()` creates NaNs of each floating type, evaluates the generic and typed Legendre APIs, and verifies that all results are NaN. `main()` dispatches the test.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- `dg-do run { target c++11 }`
- `dg-require-c-std ""`, `dg-add-options ieee`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file is the domain-semantics check for `17_legendre` and complements the compile-only exposure tests and reference-table accuracy test.

## Risks
- Only one order is sampled.
- It does not inspect normalization, sign conventions, or non-NaN exceptional values.

## Test/Build Signals
- Expected action: all `VERIFY` checks pass at runtime.
- Failure indicates NaN handling is inconsistent across overloads.
