# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/14_expint/check_nan.cc

## Purpose
This runtime test validates NaN propagation for the exponential integral special function. It ensures all public overload forms return NaN when given a quiet NaN input.

## Important APIs/Data Structures
- `std::expint`, `std::expintf`, `std::expintl`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- `VERIFY`

## Control Flow
`test01()` creates float, double, and long double quiet NaNs, evaluates five call forms, and verifies every result is NaN. `main()` invokes `test01()`.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- `dg-do run { target c++11 }`
- `dg-require-c-std ""`, `dg-add-options ieee`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file is the domain-behavior check for `expint` in the libstdc++ special-functions tests. It complements compile-only symbol exposure tests and the table-driven accuracy test in the same directory.

## Risks
- It only checks quiet-NaN handling, not infinities, poles, signed zeros, or exceptions.
- If a platform folds NaNs unusually, failures may reflect the underlying math environment rather than only libstdc++.

## Test/Build Signals
- Expected action: run successfully and keep all `VERIFY` checks true.
- Any failure means at least one overload mishandles NaN propagation.
