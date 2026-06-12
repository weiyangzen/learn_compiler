# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/move_alloc.pass.cpp

## Purpose
This libc++ conformance test covers move construction with allocator for C++23 `std::flat_map`. It focuses on allocator-extended move construction for flat_map when supplied allocator may match or differ from source storage.

## Important APIs/Data Structures
Key APIs and fixtures include move constructor with allocator, `keys()/values()` allocator access, `std::ranges`, `test_allocator`, `test_less`, `check_possible_values`. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
For each container combination, the test moves a source map into a destination with explicit allocator arguments and validates content, comparator state, allocator ids, and moved-from/source behavior. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses `<flat_map>`, ranges, containers, libc++ allocator/comparator helpers and `helpers.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Covers the allocator-aware move path that may either steal storage or element-move depending on allocator compatibility. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Different allocators can force per-element moves and duplicate normalization must still remain intact; both underlying containers must receive the same supplied allocator. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only; runtime and conditional constexpr checks. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
