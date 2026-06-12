# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.cons/move_exceptions.pass.cpp

## Purpose
This libc++ conformance test covers move construction exception safety for C++23 `std::flat_map`. It focuses on exception safety when flat_map construction from moved key/value containers throws during invariant repair.

## Important APIs/Data Structures
Key APIs and fixtures include constructor from key/mapped containers, custom `EvilContainer` throwing on erase/move-like operations, `is_permutation`, `std::less`. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
The test creates an `EvilContainer`-backed flat_map construction scenario that throws, catches the exception, and verifies the original key and value containers still contain permutations of their original data. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Depends on exceptions, `<flat_map>`, vectors, algorithms, and `helpers.h`. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Covers strong/basic exception safety around moving external containers into the adaptor and deduplicating keys. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Repairing duplicates after partially moving containers can corrupt source containers if exception paths are not carefully ordered. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only and skipped with no-exceptions; runtime assertions. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
