# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/erase_key.pass.cpp

## Purpose
This libc++ conformance test covers erase by key for C++23 `std::flat_map`. It focuses on key-based erase for flat_map with normal comparators.

## Important APIs/Data Structures
Key APIs and fixtures include `erase(const key_type&)`, returned count, `TransparentComparator` default parameter in tests, `MoveOnly`-style comparable values through helpers. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
Templated tests erase absent and present keys from maps, verifying return counts, contents, and repeated erase behavior across backing containers and comparator variants. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Depends on compare/concepts, `<flat_map>`, containers, `MinSequenceContainer.h`, `helpers.h`, min_allocator, and test macros. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Validates associative erase semantics on sorted flat storage. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Search/erase must use comparator consistently and remove only one unique-key entry. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime and conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
