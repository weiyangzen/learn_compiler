# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/headers/algorithm/parallel_algorithm_mixed2.cc

## Purpose
Ensures declarations remain usable when standard and parallel algorithm headers are mixed in the opposite include order.

## Important APIs/Data Structures
- Algorithms under test: mixing <parallel/algorithm> with <algorithm>.
- Local helpers and test entry points: test.
- Included headers shaping the test surface: <parallel/algorithm>, <vector>, <algorithm>.

## Control Flow
- The file is organized around helper routines `test` that are consumed by the testsuite harness or by compile-time assertions.

## Dependencies
- Direct headers: <parallel/algorithm>, <vector>, <algorithm>.
- Depends on libstdc++ parallel-mode configuration and, in these tests, OpenMP-enabled compilation flags.

## Integration Points
- This file integrates at the header surface, acting as a compile fence around declarations and include-order interactions rather than algorithm semantics.

## Risks
- Compile-only coverage will not catch semantic regressions after successful instantiation; it is limited to declaration, overload, and constraint viability.

## Test/Build Signals
- Primary testsuite mode: compile-only test in the default testsuite dialect.
- DG directives present: // { dg-do compile }; // { dg-require-parallel-mode "" }; // { dg-options "-fopenmp" { target *-*-* } }.
