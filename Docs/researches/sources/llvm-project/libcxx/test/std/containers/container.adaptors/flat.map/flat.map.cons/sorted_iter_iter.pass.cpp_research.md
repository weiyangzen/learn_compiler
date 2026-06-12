# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/sorted_iter_iter.pass.cpp

## Purpose
This libc++ conformance test covers sorted_unique iterator constructors for C++23 `std::flat_map`. It focuses on constructing flat_map from sorted unique iterator ranges with optional comparator and allocator.

## Important APIs/Data Structures
Key APIs and fixtures include `std::sorted_unique`, iterator-pair constructors, `cpp17_input_iterator` and other test iterators, `MinSequenceContainer`, allocators. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
Generic tests build maps from sorted pair arrays through multiple iterator categories, then allocator tests repeat with explicit allocator and comparator combinations. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Depends on `<flat_map>`, sequence containers, iterator helpers, allocator helpers, comparator helpers, and `test_macros.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Covers the sorted_unique legacy iterator construction path. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
The tag changes preconditions and complexity expectations; accepting too-weak iterators or mishandling allocator overloads are likely regressions. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime and conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
