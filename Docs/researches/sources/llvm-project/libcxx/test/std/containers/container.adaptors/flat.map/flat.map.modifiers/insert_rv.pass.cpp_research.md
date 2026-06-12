# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/insert_rv.pass.cpp

## Purpose
This libc++ conformance test covers insert rvalue for C++23 `std::flat_map`. It focuses on inserting rvalue pair-like values into flat_map.

## Important APIs/Data Structures
Key APIs and fixtures include `insert(value_type&&)`, `MoveOnly`, move-state checks, duplicate handling. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
The helper inserts rvalue pairs into maps, verifies returned iterator/bool for existing and new keys, and checks which move-only objects were consumed under duplicate versus insertion paths. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses `<flat_map>`, containers, `MoveOnly.h`, `MinSequenceContainer.h`, helpers, min_allocator, and test macros. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Covers basic rvalue insert semantics and move-only support. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Duplicate insertion must not over-consume movable inputs, while successful insertion must move values into split storage correctly. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime and conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
