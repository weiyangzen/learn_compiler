# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.partitions/partition.pass.cpp

## Purpose
Conformance coverage for classic `std::partition` over forward, bidirectional, random-access, and raw pointer iterators. The file checks partition position and postcondition rather than preserving element order, matching the algorithm contract.

## Important APIs/Data Structures
`std::partition`, `is_odd`, iterator wrappers from `test_iterators.h`, `base()` for wrapper unwrapping, and `TEST_CONSTEXPR_CXX20`. Test data is a fixed integer array rewritten for mixed, empty, all-false, all-true, and single-exception cases.

## Control Flow
The templated `test<Iter>` function mutates the array through multiple scenarios, calls `std::partition`, asserts the returned iterator location, and scans both sides of the returned boundary for predicate truth and falsehood. `main` instantiates the test over supported iterator categories and repeats it in `static_assert` for C++20.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `test_macros.h`, and `test_iterators.h`. The iterator wrappers are the principal dependency because they expose category-specific behavior.

## Integration Points
Sits in the classic partition algorithm tests and validates libc++'s implementation through the public `<algorithm>` API. It complements `stable_partition.pass.cpp` by not requiring order stability.

## Risks
A buggy implementation could return the wrong boundary while still separating some elements, or incorrectly handle forward iterators where bidirectional shortcuts are unavailable. Edge cases with all true/all false ranges are explicitly covered.

## Test/Build Signals
Runtime asserts cover every scenario. C++20 constexpr support is checked by `static_assert` under `TEST_STD_VER >= 20`.
