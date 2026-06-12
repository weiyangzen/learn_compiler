# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/07_conf_hyperg/compile_2.cc

## Purpose
This file validates the `<tr1/math.h>` view of the TR1 confluent hypergeometric API, using global names instead of `std::tr1`.

## Important APIs/Data Structures
- `conf_hyperg`
- `conf_hypergf`
- `conf_hypergl`
- Three local argument triples covering float, double, and long double

## Control Flow
- `test01` constructs sample inputs and issues direct calls to each symbol spelling.
- The file has no runtime path; successful compilation is sufficient.

## Dependencies
- `<tr1/math.h>`

## Integration Points
- Ensures the C-header-based TR1 declarations remain available and aligned with the C++ header surface.

## Risks
- Compile-only scope means numerical or runtime defects are not observable.
- Signature correctness is only checked insofar as these simple calls compile.

## Test/Build Signals
- `// { dg-do compile }` indicates a pure compile-pass test.
