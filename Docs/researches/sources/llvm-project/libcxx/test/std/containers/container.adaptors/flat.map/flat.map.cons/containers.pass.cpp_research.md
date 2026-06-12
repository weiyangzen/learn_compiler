# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/containers.pass.cpp

## Purpose
This libc++ conformance test covers container-pair constructors for C++23 `std::flat_map`. It focuses on constructing `std::flat_map` from separate key and mapped containers, including duplicate key normalization, comparator capture, explicit(false) copy-list initialization, move-only mapped values, and allocator replacement/retention.

## Important APIs/Data Structures
Key APIs and fixtures include constructor overloads taking key_container_type/mapped_container_type with optional comparator and allocator; `keys()`, `values()`, `key_comp()`, `check_possible_values`, `test_less`, `test_allocator`, `min_allocator`, and `MoveOnly`. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
The templated `test<KeyContainer, ValueContainer>` builds maps from duplicate-heavy containers, checks sorted unique keys and allowed values, repeats with move-only and allocator-aware containers, then `test()` runs vector and deque combinations plus allocator SFINAE static assertions. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Depends on `<flat_map>`, sequence containers, algorithms, and libc++ test helpers `helpers.h`, `MoveOnly.h`, `test_allocator.h`, `test_iterators.h`, `test_compare.h`, and `test_macros.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Covers the main flat_map constructor family that owns the invariant repair path from arbitrary paired containers into sorted unique key/value storage. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Duplicate-key value choice is intentionally implementation-permitted, so assertions must allow several values; allocator overload constraints are easy to regress when key and mapped containers use different allocators. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
Lit excludes pre-C++23 modes; runtime assertions plus C++26 constexpr static_assert signal constructor behavior and compile-time viability. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
