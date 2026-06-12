# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/12_ellint_2/check_nan.cc

## Purpose
This runtime test validates NaN propagation for the incomplete elliptic integral of the second kind. It checks both NaN modulus `k` and NaN amplitude `phi`.

## Important APIs and Data Structures
- `std::ellint_2`, `std::ellint_2f`, and `std::ellint_2l`.
- `std::numeric_limits<T>::quiet_NaN()`.
- `std::atan2` for a finite angle input.
- `VERIFY` and `std::isnan`.

## Control Flow
`test01()` makes `k` NaN and keeps `phi` finite. `test02()` makes `phi` NaN while holding `k` at `0.5`. `main()` runs both checks and asserts NaN outputs from all overload variants.

## Dependencies
- `<cmath>` and `testsuite_hooks.h`.
- Runtime DejaGNU directives requiring C library support and IEEE-oriented options.

## Integration Points
This file covers exceptional-input semantics for `ellint_2` and pairs with the value and compile probes for the same API family.

## Risks
- It depends on transitive availability of `std::numeric_limits`.
- Only NaN cases are checked; domain edges and singular regimes are out of scope.

## Test/Build Signals
- `dg-add-options ieee` signals that portable NaN behavior matters to the test's contract.
- The structure intentionally mirrors `ellint_1/check_nan.cc`, which is useful for cross-family consistency.

