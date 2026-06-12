# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/conf_hyperg/compile.cc

## Purpose
This compile-only test ensures the confluent hypergeometric overload set is declared and callable for `float`, `double`, and `long double`.

## Important APIs/Data Structures
It calls `__gnu_cxx::conf_hyperg`, `conf_hypergf`, and `conf_hypergl` with representative `a`, `c`, and `x` values of each floating-point type.

## Control Flow
`test01` declares sample arguments, invokes each overload, and relies on successful compilation as the pass condition.

## Dependencies
The source depends on `<cmath>` and the testsuite-provided special-function feature macro.

## Integration Points
It validates namespace exposure and overload resolution for the libstdc++ extension API before runtime NaN and value tests exercise semantics.

## Risks
The file catches only signature/visibility regressions, not numerical or domain-behavior defects.

## Test/Build Signals
This is a `{ dg-do compile { target c++11 } }` test built with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__` and skipped under strict dialects without extensions.
