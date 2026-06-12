# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/headers/c++1998/complex.cc

## Purpose
This compile-only regression test ensures TR1 `<tr1/complex>` remains usable when the C compatibility header `<complex.h>` is present first.

## Important APIs/Data Structures
It includes `<bits/c++config.h>`, optionally `<complex.h>`, then `<tr1/complex>`, and declares `std::complex<double> x;` as the observable usage point.

## Control Flow
Preprocessor conditionals decide whether the C complex header is available. The compile then checks that the TR1 complex header still parses and exposes `std::complex` correctly.

## Dependencies
Dependencies are the configuration macro `_GLIBCXX_HAVE_COMPLEX_H`, the C and TR1 complex headers, and compile-only dg execution.

## Integration Points
It guards the interop boundary between C compatibility headers and libstdc++ complex declarations.

## Risks
The test is narrowly focused on inclusion compatibility and a single declaration use, so deeper numeric semantics are out of scope.

## Test/Build Signals
Compile-only signal from: // { dg-do compile }.
