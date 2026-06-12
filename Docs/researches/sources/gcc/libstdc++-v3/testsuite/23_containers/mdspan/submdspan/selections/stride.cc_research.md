# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/selections/stride.cc

## Purpose
Layout-specific runtime driver for the shared submdspan selection suite under `std::layout_stride`.

## Important APIs/Data Structures
Instantiates `test_all<std::layout_stride>()`, letting the shared harness create strided source mappings and sliced views.

## Control Flow
`main` calls the shared suite and exits.

## Dependencies
Local test helpers: "testcases.h".

## Integration Points
This matters because many non-canonical submdspan slices fall back to `layout_stride`, so giving that case its own executable helps localize regressions.

## Risks
The wrapper itself carries no additional logic and therefore no independent diagnostic depth.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++26 } }; { dg-timeout-factor 4 }
