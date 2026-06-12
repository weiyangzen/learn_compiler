# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/14_ellint_3/check_nan.cc

## Purpose
This file verifies NaN propagation for the incomplete elliptic integral of the third kind. It checks each parameter position independently because the function accepts modulus `k`, characteristic `nu`, and amplitude `phi`.

## Important APIs/Data Structures
The file tests `std::tr1::ellint_3`, `std::tr1::ellint_3f`, `std::tr1::ellint_3l`, and `std::tr1::isnan`. Finite setup values are `k = 0.5`, `nu = 0.2`, and `phi = atan2(1, 1)`, while exceptional values are quiet NaNs from `std::numeric_limits`.

## Control Flow
`test01` makes `k` NaN, `test02` makes `nu` NaN, and `test03` makes `phi` NaN. Each routine evaluates the float, double, and long double APIs plus the generic overload, asserts all outputs are NaN, and `main` runs all three tests.

## Dependencies
It includes `<tr1/cmath>` and `<testsuite_hooks.h>`, and requests IEEE options through DejaGnu. The test relies on standard quiet-NaN support and on `atan2` for the finite reference angle.

## Integration Points
This is the exceptional-input test currently listed for the `ellint_3` directory. It provides parameter-position coverage that the first- and second-kind NaN tests do not need because those functions take only two inputs.

## Risks
Only NaN propagation is tested here; there is no listed compile-only or value-table companion in this work item for `ellint_3`. As a result, interface coverage and numeric agreement for ordinary inputs are not checked by this subset.

## Test/Build Signals
The file requires a C standard library, adds IEEE options, and contains a normal runtime `main`. A passing run means NaN propagates correctly when injected into any of the three input positions.
