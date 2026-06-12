# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/copy_assign.addressof.compile.pass.cpp

## Purpose
This libc++ conformance test covers copy assignment address-of robustness for C++23 `std::flat_map`. It focuses on compile-only check that flat_map copy assignment does not depend on overloaded `operator&` for key/value pairs.

## Important APIs/Data Structures
Key APIs and fixtures include copy assignment operator and `operator_hijacker` helper types that make ordinary address-taking unsafe. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
The `test()` function creates a `std::flat_map` over hijacker-related pair/value types and performs copy assignment; successful compilation is the signal. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Includes `<flat_map>`, `<utility>`, `operator_hijacker.h`, and `test_macros.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Protects implementation internals that may use `std::addressof` while assigning zipped key/value storage. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
A refactor that takes raw addresses through `&obj` can fail only for unusual user types and would be caught here at compile time. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only compile-pass test with no runtime main requirement. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
