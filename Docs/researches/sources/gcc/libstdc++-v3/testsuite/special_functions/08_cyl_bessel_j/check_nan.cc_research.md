# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/08_cyl_bessel_j/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for cylindrical Bessel `J_nu(x)` when either the argument or the order is NaN.

## Important APIs/Data Structures
- `std::cyl_bessel_j`, `std::cyl_bessel_jf`, `std::cyl_bessel_jl`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- `VERIFY`

## Control Flow
- `test01()` checks NaN in `x` with finite `nu = 0`.
- `test02()` checks NaN in `nu` with finite `x = 1`.
- Each helper calls all three precision families and verifies NaN results.
- `main()` runs both helpers.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- IEEE test options

## Integration Points
- The warning-prune directive matches the neighboring `cyl_bessel_i` NaN test, suggesting shared implementation-side warning behavior in the math backend.
- This file is the only requested `08_cyl_bessel_j` source, so it serves as the subset's sole direct signal for `J` NaN semantics.

## Risks
- Only NaN propagation is exercised; no reference-value or regression cases are present in this work item for `cyl_bessel_j`.

## Test/Build Signals
- `dg-do run`
- `dg-add-options ieee`
- `dg-prune-output ".*warning: tgammal has lower than advertised precision"`
- All NaN checks must succeed.
