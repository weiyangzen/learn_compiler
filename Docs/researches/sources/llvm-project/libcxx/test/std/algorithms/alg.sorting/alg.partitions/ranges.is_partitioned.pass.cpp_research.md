# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.partitions/ranges.is_partitioned.pass.cpp

## Purpose
This C++20 test verifies `std::ranges::is_partitioned` for iterator/sentinel and range overloads. It checks concepts, predicate constraints, projections, `std::invoke`, input iterator support, sentinel support, and constexpr execution.

## Important APIs/Data Structures
- `std::ranges::is_partitioned(I, S, Pred, Proj)` and `std::ranges::is_partitioned(R&&, Pred, Proj)`.
- Concepts `HasIsPartitionedIt`, `HasIsPartitionedItPred`, `HasIsPartitionedR`, and `HasIsPartitionedRPred`.
- libc++ malformed iterator/range/predicate types from `almost_satisfies_types.h`.
- Iterator wrappers from C++17 input through contiguous and raw pointers.

## Control Flow
Static assertions check invalid input iterator, sentinel, range, and predicate cases. `test_iterators` runs each overload on partitioned, all-true, all-false, non-partitioned, empty, singleton, and boundary partition-point arrays. `test` dispatches across iterator categories and then verifies member-pointer predicate/projection invocation with a local `S` type. Runtime and constexpr execution use the same `test`.

## Dependencies
Uses `<algorithm>`, `<array>`, and libc++ `almost_satisfies_types.h`/`test_iterators.h`.

## Integration Points
This file validates the C++20 ranges partition query implementation and its predicate/projection concept constraints.

## Risks
`is_partitioned` only requires input iterators, so the test must avoid assumptions needing multipass iteration. Projection/member-pointer cases catch regressions in `std::invoke` plumbing.

## Test/Build Signals
Constraint `static_assert`s indicate compile-time API correctness. Runtime asserts and `static_assert(test())` verify behavior and constexpr support.
