# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/conf_hyperg/check_nan.cc

## Purpose
This runtime test checks NaN propagation for the confluent hypergeometric function overload family when each of its three parameters is NaN in turn.

## Important APIs/Data Structures
It uses `__gnu_cxx::conf_hyperg`, `conf_hypergf`, `conf_hypergl`, `std::numeric_limits<>::quiet_NaN()`, `std::isnan`, and `VERIFY`.

## Control Flow
`test01` verifies NaN in parameter `a` propagates through all overloads. `test02` repeats the check with NaN in parameter `c`, and `test03` does the same with NaN in parameter `x`. `main` runs all three cases.

## Dependencies
The file depends on `<cmath>` and `<testsuite_hooks.h>`, with testsuite flags enabling special math functions and IEEE behavior.

## Integration Points
It exercises argument-domain robustness for a three-argument libstdc++ extension function and complements compile and accuracy coverage in the same directory.

## Risks
Only NaN propagation is tested; infinities, singular parameter combinations, and finite-value stability remain outside this file.

## Test/Build Signals
This is a `{ dg-do run { target c++11 } }` test with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`, `{ dg-require-c-std "" }`, IEEE add-options, and strict-dialect skip rules.
