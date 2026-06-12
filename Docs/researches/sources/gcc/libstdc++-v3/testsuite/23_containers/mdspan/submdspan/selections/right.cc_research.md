# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/selections/right.cc

## Purpose
Layout-specific runtime driver for the shared submdspan selection suite under `std::layout_right`.

## Important APIs/Data Structures
Uses the same `test_all` harness as the other drivers, instantiated for the right-oriented standard layout.

## Control Flow
`main` delegates to the shared selection harness and does no additional work locally.

## Dependencies
Local test helpers: "testcases.h".

## Integration Points
It keeps right-layout slice behavior visible as a separate dg case and complements the left-layout driver.

## Risks
Like the other wrappers, it is only as informative as the shared harness and the underlying layout implementation.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++26 } }; { dg-timeout-factor 4 }
