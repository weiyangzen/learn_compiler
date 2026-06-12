# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/13_ellint_3/check_nan.cc

## Purpose
This runtime test checks NaN propagation for the incomplete elliptic integral of the third kind. Unlike the first- and second-kind tests, it covers three independent inputs: modulus `k`, characteristic `nu`, and amplitude `phi`.

## Important APIs and Data Structures
- `std::ellint_3`, `std::ellint_3f`, and `std::ellint_3l`.
- `std::numeric_limits<T>::quiet_NaN()` for invalid inputs.
- `std::atan2(1, 1)` for a finite `phi`.
- `VERIFY` and `std::isnan`.

## Control Flow
`test01()` injects NaN into `k` while keeping `nu = 0.2` and `phi = pi / 4` finite. `test02()` injects NaN into `nu` with finite `k` and `phi`. `test03()` injects NaN into `phi` with finite `k` and `nu`. `main()` runs all three and checks every overload family.

## Dependencies
- `<cmath>` and `testsuite_hooks.h`.
- Runtime DejaGNU harness with `dg-require-c-std` and `dg-add-options ieee`.

## Integration Points
Within this work item, this is the only third-kind elliptic test file, so it is the sole local signal for `ellint_3` behavior. It integrates with the same special-function opt-in macro and testsuite harness as the other files, but only covers exceptional inputs in this subset.

## Risks
- `std::numeric_limits` is again used without a direct `<limits>` include.
- Because this subset does not include the matching value or compile probes, coverage here is incomplete relative to the neighboring special-function groups.
- The test only checks NaN propagation and not domain singularities associated with the third parameterization.

## Test/Build Signals
- `dg-do run` and `dg-add-options ieee` make this a runtime exceptional-case test.
- The presence of three separate `test0N()` functions is the main structural signal that `ellint_3` has one more independent input than `ellint_1` and `ellint_2`.

