# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/move_assign_clears.pass.cpp

## Purpose
This libc++ conformance test covers move assignment clears source components for C++23 `std::flat_map`. It focuses on libc++-specific moved-from cleanup behavior for flat_map move assignment when element moves mutate values.

## Important APIs/Data Structures
Key APIs and fixtures include move assignment, custom `MoveNegates` and `MoveClears` value types, `MinSequenceContainer`, `keys()` and `values()` observability. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
Templated tests move-assign maps whose element move operations visibly negate or clear payloads, then verify destination contents and that source key/value containers are cleared consistently. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses `<compare>`, algorithms, standard containers, `<flat_map>`, and local helpers `helpers.h`/`test_macros.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Targets invariant preservation after move assignment, especially avoiding stale keys paired with moved-out mapped values. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
This checks a library behavior beyond simple equality; changes to moved-from cleanup strategy can break it even when destination behavior is correct. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime and conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
