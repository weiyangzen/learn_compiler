# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/move.pass.cpp

## Purpose
This libc++ conformance test covers move construction for C++23 `std::flat_map`. It focuses on move-constructing flat_map, including comparator and allocator state transfer and moved-from container observations.

## Important APIs/Data Structures
Key APIs and fixtures include move constructor, `key_comp()`, `keys()/values()`, `test_less`, `test_allocator`, `MoveOnly`, `min_allocator`. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
Templated cases move maps with ordinary and move-only values, check destination contents/comparator/allocator state, and inspect moved-from maps where the test helpers make that observable. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses algorithms, `<flat_map>`, containers, `MoveOnly.h`, allocator and comparator helpers, `helpers.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Exercises efficient ownership transfer of the two parallel underlying containers. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Moved-from state is only partly specified; tests must focus on libc++ helper-observable guarantees without overgeneralizing to the standard. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime plus conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
