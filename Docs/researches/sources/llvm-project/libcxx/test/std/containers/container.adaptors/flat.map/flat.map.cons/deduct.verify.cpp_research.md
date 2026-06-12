# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/deduct.verify.cpp

## Purpose
This libc++ conformance test covers deduction guide diagnostics for C++23 `std::flat_map`. It focuses on negative compile verification that invalid flat_map CTAD forms produce expected diagnostics.

## Important APIs/Data Structures
Key APIs and fixtures include ill-formed deduction attempts for arrays, tuple-like/pair-like values, sorted tags, and incompatible argument sets; expected-error comments. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
A single `test()` body declares invalid `std::flat_map` variables and relies on libc++ verify mode to match compiler errors. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses `<flat_map>`, `<array>`, `<tuple>`, `<functional>`, and pair aliases. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Complements positive CTAD tests by locking down failure behavior for unsupported constructor shapes. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Diagnostic text can be compiler-sensitive; expected-error annotations must track legitimate wording shifts while still confirming substitution failure. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only `.verify.cpp` test, built in diagnostic verification mode rather than run. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
