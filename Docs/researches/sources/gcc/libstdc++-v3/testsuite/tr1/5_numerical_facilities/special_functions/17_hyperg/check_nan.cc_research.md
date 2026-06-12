# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/17_hyperg/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for the TR1 generalized hypergeometric interface `hyperg`. It checks that NaN in any one of the four scalar parameters produces NaN results across the `float`, `double`, and `long double` overload families.

## Important APIs/data structures
- `std::tr1::hyperg`, `std::tr1::hypergf`, `std::tr1::hypergl`.
- `std::numeric_limits<T>::quiet_NaN()`.
- `std::tr1::isnan<T>`.
- `VERIFY(...)`.
- Four test functions, each representing one parameter position: `a`, `b`, `c`, or `x`.

## Control flow
`test01()` injects NaN into parameter `a` while keeping `b`, `c`, and `x` finite. `test02()` moves the NaN to `b`, `test03()` to `c`, and `test04()` to `x`. Each function evaluates the generic and suffixed overloads and asserts that all results are NaN. `main()` runs all four cases sequentially.

## Dependencies
- `<tr1/cmath>` for `hyperg` and NaN classification helpers.
- `<testsuite_hooks.h>` for `VERIFY`.
- DejaGnu directives:
  - `dg-require-c-std ""`
  - `dg-add-options ieee`

## Integration points
This file provides exceptional-input coverage for a four-argument special function whose domain behavior is more complex than the single-argument tests nearby. It validates the public TR1 API contract that indeterminate inputs are not silently converted into finite outputs.

## Risks
- Only one NaN parameter at a time is tested; multi-NaN interactions and infinities are not covered.
- The file checks classification only and says nothing about floating-point flags, diagnostics, or domain-error reporting.
- It uses a single finite baseline tuple for the non-NaN parameters, so path-specific behavior tied to other parameter regions is not exercised.

## Test/build signals
- The four-function structure is a strong signal that parameter-position sensitivity matters for this API.
- IEEE-specific dg options indicate the assertions depend on predictable NaN semantics from the target runtime.
