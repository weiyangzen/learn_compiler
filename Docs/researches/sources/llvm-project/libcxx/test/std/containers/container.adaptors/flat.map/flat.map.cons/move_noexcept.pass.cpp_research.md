# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/move_noexcept.pass.cpp

## Purpose
This libc++ conformance test covers move constructor noexcept for C++23 `std::flat_map`. It focuses on noexcept specification and comparator move behavior for flat_map move construction.

## Important APIs/Data Structures
Key APIs and fixtures include move constructor, `std::is_nothrow_move_constructible_v`, custom allocators/comparators, `MoveSensitiveComp`. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
The main function static_asserts noexcept expectations for default/custom allocator and comparator combinations, then constructs a map with a move-sensitive comparator to assert comparator move state is propagated. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses `<flat_map>`, memory/type traits headers, vectors/deques, `MoveOnly.h`, and `test_allocator.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Ensures public move construction traits align with flat_map member behavior. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
A wrong noexcept condition can either pessimize generic code or create terminate-on-throw hazards; comparator state transfer is a separate semantic risk. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime plus compile-time static_asserts. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
