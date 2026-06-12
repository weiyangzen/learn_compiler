# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/deduct_pmr.pass.cpp

## Purpose
This libc++ conformance test covers PMR deduction guides for C++23 `std::flat_map`. It focuses on CTAD behavior for `std::pmr::flat_map` using polymorphic allocators and memory resources.

## Important APIs/Data Structures
Key APIs and fixtures include PMR alias template, `std::pmr::polymorphic_allocator`, `std::pmr::new_delete_resource`, container-pair and comparator deduction helpers. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
Two helper functions construct pmr flat_maps from key/value containers with and without comparators, checking deduced types, values, and allocator/resource propagation. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Depends on `<memory_resource>`, standard containers/ranges, `<flat_map>`, and `test_allocator.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Verifies the pmr namespace alias integrates with flat_map deduction and allocator-aware constructors. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
PMR availability varies by platform; allocator resource propagation through both underlying containers is the main regression risk. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only and skipped when PMR is unavailable; runtime assertions. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
