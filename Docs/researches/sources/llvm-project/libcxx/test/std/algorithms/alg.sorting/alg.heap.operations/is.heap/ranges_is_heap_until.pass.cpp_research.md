# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/is.heap/ranges_is_heap_until.pass.cpp

## Purpose
Tests C++20 `std::ranges::is_heap_until` for iterator/sentinel and range overloads, ensuring the returned iterator identifies the first heap violation.

## Important APIs/Data Structures
Uses `std::ranges::is_heap_until`, `std::ranges::subrange`, `std::array`, concept probes `HasIsHeapUntilIter` and `HasIsHeapUntilRange`, and iterator adapters from `test_iterators.h`.

## Control Flow
Static assertions cover constraints. `test_one` compares returned iterators to expected offsets via `base()`, then `test_iterators` expands coverage over random-access, contiguous, pointer, const pointer, and sentinel-wrapped forms. Additional blocks test custom comparator and projection behavior.

## Dependencies
Requires C++20 ranges/concepts support plus `almost_satisfies_types.h` and `test_iterators.h`.

## Integration Points
Exercises borrowed iterator return behavior for range overloads and the projection/comparator plumbing used by the ranges heap algorithms.

## Risks
Offset expectations are hand-coded. Projection tests use small examples, so they catch forwarding errors but not broad ordering edge cases.

## Test/Build Signals
Unsupported before C++20; runtime and compile-time execution both happen through `test()` and `static_assert(test())`.
