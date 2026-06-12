# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/testcase.h

## Purpose
Defines the plain data carriers used by the TR1 special-function tests to hold expected outputs, input parameters, and sometimes a trailing reference value field. It is infrastructure rather than an executable test and gives the rest of the special-function directory a uniform fixture shape.

## Important APIs/Data Structures
The file is a sequence of POD templates such as `testcase_hyperg`, `testcase_laguerre`, `testcase_legendre`, `testcase_riemann_zeta`, `testcase_sph_bessel`, `testcase_sph_legendre`, and `testcase_sph_neumann`. Each struct names the inputs needed by one math function family and stores the reference result in `f0`.

## Control Flow
There is no runtime control flow. Other tests include this header, declare static `dataNNN[]` arrays of these structs, and iterate over those arrays in templated comparison helpers.

## Dependencies
The header is self-contained and does not include other headers. Its only dependency is C++ template syntax and consistent field naming expected by consumers.

## Integration Points
`check_value_pos.cc` in the zeta directory includes `../testcase.h`, and the overall directory expects these layouts to match the templates consumed by comparison loops. The header mirrors the role often played elsewhere by `<specfun_testcase.h>` in libstdc++ special-function tests.

## Risks
Because the structs are duplicated type contracts, any field-order or naming drift would silently break initializer lists or cause consumers to read the wrong columns. There is no compile-time validation here beyond successful inclusion in downstream tests.

## Test/Build Signals
This file has no `main()` and no DejaGnu directives. The build signal is transitive: downstream compile/run tests fail if these POD layouts stop matching their static data tables.
