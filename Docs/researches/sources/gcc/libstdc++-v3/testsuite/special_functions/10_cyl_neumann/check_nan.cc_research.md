# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/10_cyl_neumann/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for `std::cyl_neumann`, covering both NaN argument `x` and NaN order `nu`.

## Important APIs and Data Structures
- `std::cyl_neumann`, `std::cyl_neumannf`, and `std::cyl_neumannl`.
- `std::numeric_limits<T>::quiet_NaN()` for bad inputs.
- `VERIFY` and `std::isnan` for result checking.

## Control Flow
`test01()` sets `nu` to zero and feeds NaN through `x`. `test02()` keeps `x` finite and makes `nu` NaN. `main()` runs both and asserts NaN results for every overload family.

## Dependencies
- `<cmath>` and `testsuite_hooks.h`.
- Runtime DejaGNU harness with C library and IEEE options.

## Integration Points
This covers exceptional-input semantics for the Neumann implementation, not its numeric accuracy. It complements the larger table-driven value test and makes sure the API obeys basic IEEE expectations when wrapped by libstdc++.

## Risks
- As in the sibling NaN tests, `std::numeric_limits` is used without a direct `<limits>` include.
- No checks cover infinities, branch cuts, or sign-sensitive special values.
- Correctness still depends on target IEEE behavior and library support for `std::isnan`.

## Test/Build Signals
- `dg-prune-output` suppresses a known `tgammal` precision warning, signaling an expected environment-specific noise source.
- `dg-add-options ieee` is the key runtime requirement for deterministic NaN handling.

