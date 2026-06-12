# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/selections/right_padded.cc

## Purpose
Layout-specific driver for the shared submdspan selection suite under right-padded mappings.

## Important APIs/Data Structures
Runs the common harness for `std::layout_right_padded<1>`, `<8>`, and `<dyn>`.

## Control Flow
`main` sequentially instantiates the shared selection logic for the three right-padded configurations.

## Dependencies
Local test helpers: "testcases.h".

## Integration Points
This gives the padded-right family its own localized execution path, mirroring the left-padded driver.

## Risks
Any semantic failure still lives in the shared harness or the mapping implementation; the wrapper contributes only layout binding.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++26 } }; { dg-timeout-factor 4 }
