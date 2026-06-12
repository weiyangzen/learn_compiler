# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/21_sph_neumann/check_nan.cc

## Purpose
Verifies NaN propagation for spherical Neumann functions across all supported floating-point overloads.

## Important APIs/Data Structures
It uses `std::numeric_limits<T>::quiet_NaN()`, `std::sph_neumann`, `std::sph_neumannf`, `std::sph_neumannl`, `std::isnan`, and `VERIFY`.

## Control Flow
`test01` builds NaN inputs for `float`, `double`, and `long double`, calls each overload for `n = 0`, and asserts every returned value is still NaN before `main` exits.

## Dependencies
Dependencies are `<cmath>` and `testsuite_hooks.h`, with testsuite directives adding IEEE options and pruning one precision warning.

## Integration Points
This is a runtime behavioral check for the libstdc++ special-functions entry points when the math library is configured for IEEE semantics.

## Risks
Only the NaN-input case is covered and only for `n = 0`, so domain-handling regressions for other orders or infinities would need other tests.

## Test/Build Signals
The `dg-add-options ieee`, `dg-do run`, and special-functions macro together define the expected build environment; any non-NaN output trips `VERIFY`.
