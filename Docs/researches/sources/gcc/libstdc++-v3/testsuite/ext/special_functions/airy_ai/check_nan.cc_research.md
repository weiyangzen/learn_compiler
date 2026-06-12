# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/airy_ai/check_nan.cc

## Purpose
This runtime test checks NaN propagation for the Airy Ai special-function overload set.

## Important APIs/Data Structures
It uses `__gnu_cxx::airy_ai`, `airy_aif`, `airy_ail`, `std::numeric_limits<>::quiet_NaN()`, `std::isnan`, and `VERIFY`.

## Control Flow
`test01` creates NaN inputs for `float`, `double`, and `long double`, calls the matching Airy Ai overloads, and verifies every result is NaN.

## Dependencies
The file depends on `<cmath>` and `<testsuite_hooks.h>`, plus special-function enablement through the testsuite compile flags.

## Integration Points
It validates libstdc++ extension math special functions when `__STDCPP_WANT_MATH_SPEC_FUNCS__` is enabled, complementing the compile and numeric-value tests.

## Risks
The file only checks NaN inputs and does not probe infinities, domain errors, or finite accuracy.

## Test/Build Signals
This is a `{ dg-do run { target c++11 } }` test with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`, IEEE options, a C-library requirement, and a strict-dialect skip rule.
