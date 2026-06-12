# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/erase_key_transparent.pass.cpp

## Purpose
This libc++ conformance test covers heterogeneous erase by key for C++23 `std::flat_map`. It focuses on transparent-comparator erase overloads using heterogeneous key types.

## Important APIs/Data Structures
Key APIs and fixtures include transparent erase overload, `TransparentComparator`, `NonTransparentComparator`, `HeterogeneousKey`, `CanErase` concept. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
Static_asserts verify overload availability only for mutable maps with transparent comparators. Runtime tests erase using heterogeneous keys and iterator-carrying key wrappers, checking counts and contents. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses `<string>`, compare/concepts, `<flat_map>`, containers, `MinSequenceContainer.h`, `helpers.h`, and test macros. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Covers C++23 heterogeneous associative erasure integration for flat_map. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Overload constraints must avoid hijacking iterator overloads or enabling non-transparent comparators; comparator consistency is critical. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime and conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
