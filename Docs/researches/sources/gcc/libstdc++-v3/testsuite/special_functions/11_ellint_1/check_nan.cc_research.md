# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/11_ellint_1/check_nan.cc

## Purpose
This runtime test checks NaN handling for the incomplete elliptic integral of the first kind. It verifies that a NaN in either the modulus `k` or the amplitude `phi` yields a NaN result for all supported floating-point entry points.

## Important APIs and Data Structures
- `std::ellint_1`, `std::ellint_1f`, and `std::ellint_1l`.
- `std::numeric_limits<T>::quiet_NaN()` for NaN construction.
- `std::atan2(1, 1)` to generate a representative finite amplitude near `pi / 4`.
- `VERIFY` and `std::isnan`.

## Control Flow
`test01()` makes `k` NaN while keeping `phi` finite. `test02()` keeps `k = 0.5` and injects NaN into `phi`. `main()` executes both tests and checks NaN results from every overload family.

## Dependencies
- `<cmath>` and `testsuite_hooks.h`.
- DejaGNU runtime directives requiring a C library and IEEE-like behavior.

## Integration Points
This is the exceptional-input companion to the value and compile tests for `ellint_1`. It validates the wrapper contract at the API boundary rather than the integration algorithm itself.

## Risks
- The file also relies on transitive visibility for `std::numeric_limits` instead of including `<limits>` directly.
- Only NaN behavior is validated; it does not probe singularities near `|k| = 1` or large-amplitude cases.

## Test/Build Signals
- `dg-add-options ieee` makes deterministic NaN semantics part of the contract.
- The use of `atan2` instead of a hard-coded literal signals the test wants a portable finite angle value from the active math environment.

