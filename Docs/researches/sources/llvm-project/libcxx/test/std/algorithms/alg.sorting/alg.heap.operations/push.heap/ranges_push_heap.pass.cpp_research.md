# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/push.heap/ranges_push_heap.pass.cpp

## Purpose
Tests C++20 `std::ranges::push_heap` overloads for constraints, exact post-push layouts, comparators, projections, invocation, and dangling.

## Important APIs/Data Structures
Uses `std::ranges::push_heap`, `std::array`, `std::ranges::subrange`, `std::ranges::dangling`, `std::sortable`, `verify_heap`, and negative concept test types.

## Control Flow
Concept probes check random-access, sentinel, comparator, and sortable requirements. `test_one` asserts the prefix before the last element is a heap, calls iterator and range overloads, and verifies the full range. Additional blocks test `greater`, member projection, member comparator/projection invocation, and temporary range returns.

## Dependencies
Requires C++20 ranges/concepts, `<memory>`, `almost_satisfies_types.h`, and `test_iterators.h`.

## Integration Points
Validates the ranges algorithm veneer around heap push logic and borrowed-range result behavior.

## Risks
The constraint probes call `std::ranges::make_heap` rather than `push_heap`, which may miss a push-specific constraint regression. Exact expected arrays can also be implementation-sensitive.

## Test/Build Signals
Unsupported before C++20; runtime and `static_assert(test())` both run.
