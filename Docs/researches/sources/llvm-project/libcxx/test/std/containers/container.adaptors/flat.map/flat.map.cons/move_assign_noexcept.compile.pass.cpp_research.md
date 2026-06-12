# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/move_assign_noexcept.compile.pass.cpp

## Purpose
This libc++ conformance test covers move assignment noexcept for C++23 `std::flat_map`. It focuses on compile-time exception specification checks for flat_map move assignment.

## Important APIs/Data Structures
Key APIs and fixtures include move assignment operator, `std::is_nothrow_move_assignable_v`, `MoveSensitiveComp`, `MoveThrowsComp`, allocator traits, PMR flat_map. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
The `test()` function static_asserts noexcept expectations for default vectors, min_allocator/test_allocator variants, comparator types, and pmr aliases. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Includes `<flat_map>`, `<memory_resource>`, `<type_traits>`, `MoveOnly.h`, allocator helpers, and test macros. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Locks down API contract used by generic code selecting fast paths based on noexcept move assignment. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Exception-spec composition across comparator and two underlying containers is subtle, especially with propagating/non-propagating allocators. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only compile-pass test. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
