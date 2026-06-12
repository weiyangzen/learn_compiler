# Research: sources/llvm-project/libcxx/test/std/containers/associative/map/map.nonmember/compare.three_way.pass.cpp

## Purpose
Tests the `std::map` non-member comparison case `compare.three_way`. map comparison operators compare stored values lexicographically; three-way tests cover C++20 comparison categories and verify files cover invalid constraints.

## Important APIs/Data Structures
Primary APIs/data structures are `std::map`, `std::pair<const Key, T>`, the `compare.three_way` operation under test, and local declarations `map`, `Key`, `T`, `Compare`, `Allocator`. Included fixtures provide allocators, comparators, iterators, move-only values, counters, or verify annotations where needed.

## Control Flow
The test constructs maps with known ordered contents, invokes the operation under test, and uses `assert` checks to validate size, iterator positions, returned values, comparator/allocator state, and source/destination validity as applicable.

## Dependencies
Depends on `cassert`, `map`, `test_container_comparisons.h`; lit annotations: UNSUPPORTED: c++03, c++11, c++14, c++17.

## Integration Points
Part of libc++ `map.nonmember` conformance coverage, connecting the public map API to the ordered tree implementation, allocator/comparator storage, standard-version feature gates, and shared test fixtures.

## Risks
Key risks are incorrect overload participation, broken unique-key ordering, lost allocator or comparator state, invalid iterator/node-handle behavior, extra construction or moves, and diagnostics drifting for negative tests.

## Test/Build Signals
Test/build signals are `UNSUPPORTED: c++03, c++11, c++14, c++17`, successful compilation for compile-only tests, expected diagnostics for verify/compile-fail tests, and passing runtime assertions for ordinary `.pass.cpp` files.
