# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/selections/left.cc

## Purpose
Layout-specific runtime driver for the shared submdspan selection suite under `std::layout_left`.

## Important APIs/Data Structures
Its only direct API use is `test_all<std::layout_left>()` from `selections/testcases.h`.

## Control Flow
`main` delegates immediately to the shared harness, which constructs source views, builds slices, and compares subview values against direct indexing.

## Dependencies
Local test helpers: "testcases.h".

## Integration Points
Keeping this as its own translation unit lets the testsuite attribute failures specifically to the left-layout instantiation of the common selection logic.

## Risks
The file adds no independent semantics beyond layout binding, so any failure must be investigated in the shared harness or the layout implementation.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++26 } }; { dg-timeout-factor 4 }
