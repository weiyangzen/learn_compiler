# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/find_first_of/constexpr.cc

## Purpose
Compile-only test for constexpr support in std::find_first_of, using `static_assert` to prove the algorithm can execute during constant evaluation in C++20 mode.

## Important APIs/Data Structures
- Algorithms under test: std::find_first_of.
- Local helpers and test entry points: test.
- Included headers shaping the test surface: <algorithm>, <array>.

## Control Flow
- The file is organized around helper routines `test` that are consumed by the testsuite harness or by compile-time assertions.
- `static_assert` is the pass/fail mechanism for 1 constexpr path(s), so success means constant-evaluation completed with the expected result.

## Dependencies
- Direct headers: <algorithm>, <array>.

## Integration Points
- The test feeds libstdc++ algorithm entry points through the GCC testsuite harness, so a failure usually signals a regression in overload resolution, iterator handling, constexpr enablement, or optimized implementation of std::find_first_of.

## Risks
- Constexpr coverage can miss non-constant runtime paths, but it is sensitive to accidental loss of `constexpr` annotations or hidden undefined behavior during constant evaluation.

## Test/Build Signals
- Primary testsuite mode: compile-only test in C++20.
- DG directives present: // { dg-do compile { target c++20 } }.
- Compile-time oracle density: 1 `static_assert` check(s).
