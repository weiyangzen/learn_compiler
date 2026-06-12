# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/airy_bi/check_value.cc

## Purpose
This runtime accuracy test compares `__gnu_cxx::airy_bi` to GNU Scientific Library reference data.

## Important APIs/Data Structures
It uses a `testcase_airy_bi<double>` dataset with 41 reference samples, a tolerance constant `toler001`, the helper template `test`, error tracking variables, and `VERIFY`.

## Control Flow
The helper walks the dataset, evaluates `__gnu_cxx::airy_bi(data[i].x)`, computes absolute and relative error against `f0`, tracks maxima, and verifies the maximum fractional error remains below tolerance. `main` runs that helper for the sole dataset.

## Dependencies
The file depends on `<limits>`, `<cmath>`, `specfun_testcase.h`, and either `<testsuite_hooks.h>` or debug-only `iostream`.

## Integration Points
It is part of the libstdc++ special-functions conformance suite and mirrors the Airy Ai value-check structure.

## Risks
The sampled grid is finite and double-only, so other precisions and out-of-grid corner cases are not directly covered.

## Test/Build Signals
The file is a `{ dg-do run { target c++11 } }` test built with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__` and skipped for strict dialects without extensions.
