# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/move_assign.pass.cpp

## Purpose
This libc++ conformance test covers move assignment for C++23 `std::flat_map`. It focuses on move-assigning flat_map values across storage/container combinations while preserving destination invariants.

## Important APIs/Data Structures
Key APIs and fixtures include move assignment operator, comparator/allocator state, `MoveOnly`, `test_less`, `min_allocator`, `test_allocator`. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
The template builds populated source and destination maps, performs move assignment, then asserts destination equality/comparator state and instantiates vector/deque/min_allocator combinations. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Depends on algorithms, strings, `<flat_map>`, containers, and libc++ move-only/allocator/comparator helpers. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Tests regular movable behavior for flat_map and is a baseline for modifiers that internally move maps or containers. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Move assignment can mishandle comparator state, leave key/value containers out of sync, or violate allocator propagation rules. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime plus conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
