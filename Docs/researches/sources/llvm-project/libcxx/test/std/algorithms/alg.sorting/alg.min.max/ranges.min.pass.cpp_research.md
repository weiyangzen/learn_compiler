# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/ranges.min.pass.cpp

## Purpose
This file tests `std::ranges::min` across two-argument, initializer-list, and range overloads. It mirrors maximum testing but verifies minimum selection, comparator/projection behavior, tie handling, constraints, range-copy requirements, and constexpr execution.

## Important APIs/Data Structures
- `std::ranges::min` overloads for values, `initializer_list`, and `input_range`.
- Concepts `HasMinR` and `HasMin2` probe overload participation.
- Local invalid/edge types: `NoLessThanOp`, `NotTotallyOrdered`, `Movable`, and `NonTrivialInt`.
- libc++ helpers provide malformed input range types, iterator wrappers, sentinels, and type assertions.

## Control Flow
Compile-time checks reject scalar single-argument calls, non-orderable/non-copyable ranges, mismatched two-argument types, and invalid range models. `test_2_arguments` validates normal min selection, reversed comparator behavior, projections, `std::invoke` support through member pointers, pointer comparisons, exact comparator/projection counts, and first-argument tie returns. `test_initializer_list` and `test_range` cover the same semantics over list and range overloads, including all input iterator categories and sentinel variants. `main` runs the test normally and at compile time.

## Dependencies
Includes standard algorithm/ranges headers plus libc++ test iterator, macro, type algorithm, and almost-satisfies helper headers. The file is C++20-only.

## Integration Points
The test integrates with libc++'s standard algorithm conformance suite and exercises the ranges niebloid implementation for minimum value selection.

## Risks
The range overload copies the selected value, so the test must keep input types copyable. Comparator/projection counts are strict. Equivalent projected values must return the first minimum, which is a common regression point.

## Test/Build Signals
Compile-time concept assertions catch signature/constraint regressions. Runtime asserts and `static_assert(test())` confirm value results, return types, and constexpr support.
