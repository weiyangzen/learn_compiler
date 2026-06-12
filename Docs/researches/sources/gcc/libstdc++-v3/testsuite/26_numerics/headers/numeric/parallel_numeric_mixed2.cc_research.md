# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/numeric/parallel_numeric_mixed2.cc

## Purpose
- This file is a libstdc++ testsuite case for numeric header coverage. It covers the reverse include-order mix between standard and parallel numeric headers.

## Important APIs/Data Structures
- Primary headers under test: <parallel/numeric>, <numeric>, <vector>.
- Key standard-library symbols exercised: std::vector, std::accumulate, std::plus, std::inner_product, std::multiplies.
- GNU helper namespaces referenced: __gnu_parallel::accumulate, __gnu_parallel::inner_product.

## Control Flow
- The core work sits in helper functions (test). In this mode the compiler or linker outcome is the real signal rather than sustained runtime behavior.

## Dependencies
- Direct includes: <parallel/numeric>, <numeric>, <vector>.
- DejaGNU directives: // { dg-do compile }, // { dg-require-parallel-mode "" }, // { dg-options "-fopenmp" { target *-*-* } }.
- Compile-time macro gates visible in the file: _GLIBCXX_PARALLEL.

## Integration Points
- Targets the GNU parallel-mode extension header, so it integrates with the libstdc++ parallel numeric layer rather than only the ISO interface.

## Risks
- Backend-dependent tests can fail for environment reasons such as missing TBB/OpenMP support even when the library logic is correct.
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile }, // { dg-require-parallel-mode "" }, // { dg-options "-fopenmp" { target *-*-* } }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: test.
