# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/accessors/debug/aligned_offset_neg.cc

## Purpose
This test targets `sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/accessors/debug/aligned_offset_neg.cc` within the libstdc++ testsuite. It focuses on negative or expected-failure coverage, runtime execution coverage, debug-mode behavior, mdspan accessor constraints. The file acts as a minimal regression probe for a specific library contract.

## Important APIs/Data Structures
Primary library surface: std::aligned_accessor. Key exercised operations: offset. Entry points/helpers defined in the file: main, test_unaligned_offset.

## Control Flow
Execution is organized around main, test_unaligned_offset. `main` is the direct harness for the regression and has no external input.

## Dependencies
Direct headers: mdspan, array. Harness directives constrain execution via // { dg-do run { target c++26 xfail *-*-* } }; // { dg-require-debug-mode "" }.

## Integration Points
The file integrates with the `mdspan` accessor layer, specifically the contract enforced by `default_accessor` or `aligned_accessor` instantiation and debug checks. Debug-mode cases exercise the wrapper layer (`__gnu_debug`) rather than the release container directly, making them sensitive to safe-iterator bookkeeping.

## Risks
Debug-mode coverage is narrow: it proves the wrapped iterator/container contract under one scenario, but not the corresponding release-mode implementation details. The accessor negative tests mainly guard constraint enforcement; they do not verify broader mdspan layout/access semantics.

## Test/Build Signals
DejaGnu directives present: // { dg-do run { target c++26 xfail *-*-* } }; // { dg-require-debug-mode "" }. A pass requires successful build and clean execution with no failed `VERIFY`, `abort`, or debug assertion. The `xfail` marker records known incompleteness, so current failure is tolerated until the underlying issue is fixed. Language mode requirements include c++26.
