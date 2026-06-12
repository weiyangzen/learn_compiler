# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/23_sph_neumann/check_nan.cc

## Purpose
Runtime edge-case test for spherical Neumann TR1 special-function entry points that checks NaN propagation across the TR1 overload set. It focuses on whether the implementation preserves quiet-NaN inputs instead of collapsing them into ordinary numeric results.

## Important APIs/Data Structures
The file exercises `std::tr1::sph_neumann`, `std::tr1::sph_neumannf`, `std::tr1::sph_neumannl` and uses `VERIFY` from `<testsuite_hooks.h>` to assert `std::tr1::isnan` on each returned value. There are no static datasets; the important values are runtime-created quiet NaNs plus simple scalar companions.

## Control Flow
main() calls `test01()`, which constructs quiet-NaN inputs, invokes the TR1 overload set once per floating type, and verifies that every result remains NaN.

## Dependencies
Dependencies are `<tr1/cmath>`, `<testsuite_hooks.h>` together with IEEE-friendly runtime behavior requested by DejaGnu.

## Integration Points
This is the runtime complement to the compile smoke tests for `23_sph_neumann`. It depends on the libstdc++ testsuite `VERIFY` machinery and, through the `ieee` test option, on a target that exposes quiet-NaN semantics predictably.

## Risks
The test only checks NaN propagation, not the broader domain-error contract, errno behavior, exceptions, or ordinary finite inputs. It also samples just one ordinary companion value per type, so mixed-argument corner cases remain outside scope.

## Test/Build Signals
DejaGnu directives are `dg-require-c-std "" ; dg-add-options ieee ; dg-prune-output ".*warning: tgammal has lower than advertised precision" `. A passing signal is successful execution with all `VERIFY` checks intact; some files also prune known precision-warning noise from target libraries.
