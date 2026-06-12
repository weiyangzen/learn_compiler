# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/sorted_container.pass.cpp

## Purpose
This libc++ conformance test covers sorted_unique container constructors for C++23 `std::flat_map`. It focuses on constructing flat_map from pre-sorted unique key and mapped containers using `std::sorted_unique`.

## Important APIs/Data Structures
Key APIs and fixtures include `std::sorted_unique_t`, container constructors, comparator/allocator overloads, `MoveOnly`, `test_less`, allocator checks. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
Templated tests pass already sorted unique containers and verify the map preserves ordering/values, handles move-only mapped values, honors comparator state, and applies supplied allocators. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses standard containers, `<flat_map>`, `MoveOnly.h`, allocator/comparator helpers, iterator helpers, and `helpers.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Covers the optimized constructor path that can trust caller-provided sorted-unique preconditions. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Because the tag promises sorted uniqueness, implementation may skip normalization; incorrect assumptions or allocator threading bugs are the main risks. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime and conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
