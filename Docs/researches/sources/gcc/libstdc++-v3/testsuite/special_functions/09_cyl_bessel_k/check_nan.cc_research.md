# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/09_cyl_bessel_k/check_nan.cc

## Purpose
This runtime test checks NaN propagation for `std::cyl_bessel_k` and its typed wrappers. It verifies that a NaN in either the argument `x` or the order `nu` produces a NaN result across `float`, `double`, and `long double`.

## Important APIs and Data Structures
- `std::cyl_bessel_k`, `std::cyl_bessel_kf`, and `std::cyl_bessel_kl`.
- `std::numeric_limits<T>::quiet_NaN()` to construct NaN inputs.
- `VERIFY` from `testsuite_hooks.h` and `std::isnan` for assertions.

## Control Flow
`test01()` holds `nu` at zero and injects NaN into `x`. `test02()` does the reverse by holding `x` at one and injecting NaN into `nu`. `main()` runs both tests, and each checks all five call forms for NaN output.

## Dependencies
- `<cmath>` for the special-function calls and `std::isnan`.
- `testsuite_hooks.h` for the test harness.
- DejaGNU requires a C standard library and IEEE-oriented options for predictable NaN behavior.

## Integration Points
This test exercises libstdc++'s domain-handling contract rather than numeric accuracy. It sits beside value tests to ensure exceptional inputs preserve IEEE-style semantics when routed through the special-function wrappers.

## Risks
- The file uses `std::numeric_limits` without including `<limits>` directly, so it relies on transitive includes.
- Only NaN inputs are covered; infinities, signed zeros, and negative-domain edge cases are not tested here.
- The test assumes `std::isnan` is stable under the chosen target and IEEE options.

## Test/Build Signals
- `dg-do run`, `dg-require-c-std`, and `dg-add-options ieee` indicate this depends on runtime IEEE behavior.
- `dg-prune-output ".*warning: tgammal has lower than advertised precision"` documents a known toolchain warning that should not fail the test.

