# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/insert_range_sorted_unique.pass.cpp

## Purpose
This libc++ conformance test covers insert_range sorted_unique for C++23 `std::flat_map`. It focuses on range insertion with `std::sorted_unique` tag for pre-sorted unique input.

## Important APIs/Data Structures
Key APIs and fixtures include `insert_range(std::sorted_unique, range)`, `CanInsertRangeSortedUnique`, ranges subrange, `MoveOnly`. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
The test statically verifies constraints, then inserts sorted unique ranges into existing maps and checks resulting contents for duplicates against existing keys and new keys. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses ranges, algorithms, `<flat_map>`, containers, `MoveOnly.h`, iterator helpers, min_allocator, and flat_map helpers. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Covers optimized trusted-input range insertion path. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
The sorted_unique tag changes assumptions about the incoming range but existing map conflicts still need correct handling. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime and conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
