# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/pmr.pass.cpp

## Purpose
This libc++ conformance test covers PMR flat_map constructors for C++23 `std::flat_map`. It focuses on behavior of `std::pmr::flat_map` constructors and allocator/resource propagation across default, range, sorted, move/copy, and from_range forms.

## Important APIs/Data Structures
Key APIs and fixtures include pmr alias, `std::pmr::polymorphic_allocator`, `std::pmr::memory_resource`, constructors, `keys().get_allocator().resource()`, comparators. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
The single main function constructs many pmr flat_maps using vectors/deques, iterators, initializer lists, sorted tags, copy/move with resources, and `from_range`, asserting values and resource identity. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Depends on `<memory_resource>`, ranges, standard containers, `<flat_map>`, `test_iterators.h`, `test_allocator.h`, and comparator helpers. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Broad integration test for the PMR alias and allocator-aware overload set. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Every constructor must thread the chosen memory_resource into both key and mapped containers; omissions can be hard to detect without resource identity checks. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only and skipped when PMR unavailable; runtime assertions. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
