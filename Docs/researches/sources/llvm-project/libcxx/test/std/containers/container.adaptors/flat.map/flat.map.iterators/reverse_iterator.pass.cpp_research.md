# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.iterators/reverse_iterator.pass.cpp

## Purpose
This libc++ conformance test covers reverse iterators for C++23 `std::flat_map`. It focuses on rbegin/rend/crbegin/crend behavior for flat_map.

## Important APIs/Data Structures
Key APIs and fixtures include reverse_iterator, const_reverse_iterator, `std::distance`, `std::next`, min_allocator/MinSequenceContainer variants. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
Templated tests create maps, verify reverse distances and dereferenced values from both mutable and const accessors, and check empty range equality. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses `<iterator>`, containers, `<flat_map>`, `MinSequenceContainer.h`, `min_allocator.h`, and test macros. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Validates reverse traversal over sorted key order for the adaptor iterator layer. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Reverse iterators must stay synchronized with underlying key/value sequences and preserve constness correctly. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime and conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
