# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/selections/left_padded.cc

## Purpose
Layout-specific driver for the shared selection suite under left-padded mappings.

## Important APIs/Data Structures
Runs `test_all` for `std::layout_left_padded<1>`, `<8>`, and `<dyn>` to cover fixed and runtime padding modes.

## Control Flow
`main` simply dispatches the shared harness once per padding configuration.

## Dependencies
Local test helpers: "testcases.h".

## Integration Points
It provides isolated padded-left execution so slice-selection regressions can be localized without merging all layouts into one test binary.

## Risks
Coverage is entirely inherited from `testcases.h`; this wrapper only determines which layout family and pad modes are exercised.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++26 } }; { dg-timeout-factor 4 }
