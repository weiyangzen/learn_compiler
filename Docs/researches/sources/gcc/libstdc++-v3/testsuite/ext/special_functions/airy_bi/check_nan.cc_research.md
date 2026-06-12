# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/airy_bi/check_nan.cc

## Purpose
This runtime test checks NaN propagation for the Airy Bi special-function overload set.

## Important APIs/Data Structures
It uses `__gnu_cxx::airy_bi`, `airy_bif`, `airy_bil`, `std::numeric_limits<>::quiet_NaN()`, `std::isnan`, and `VERIFY`.

## Control Flow
`test01` builds NaN inputs for all three floating-point precisions, calls the overload family, and verifies each returned value is NaN.

## Dependencies
The file depends on `<cmath>`, `<testsuite_hooks.h>`, and the special-function enablement macro.

## Integration Points
It complements the Airy Bi compile and value tests in the same directory and follows the standard special-function testsuite pattern.

## Risks
Only NaN handling is checked; infinities, finite accuracy, and exceptional numeric ranges are not covered here.

## Test/Build Signals
This is a `{ dg-do run { target c++11 } }` test with IEEE-oriented options, a C-library requirement, and strict-dialect skip directives.
