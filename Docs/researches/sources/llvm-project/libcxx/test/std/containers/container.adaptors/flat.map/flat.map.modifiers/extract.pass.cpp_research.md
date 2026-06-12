# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/extract.pass.cpp

## Purpose
This libc++ conformance test covers extract underlying containers for C++23 `std::flat_map`. It focuses on rvalue-qualified `flat_map::extract` returning the key and mapped containers.

## Important APIs/Data Structures
Key APIs and fixtures include `extract() &&`, `containers` return object/structured binding, `CanExtract` concept, `keys()`/`values()` comparison. The primary data structure under test is `std::flat_map`, whose observable state is split across sorted unique `keys()` storage and corresponding `values()` storage.

## Control Flow
Static_asserts ensure extract is only available on rvalue maps. Runtime tests move-extract populated maps and compare returned key and value containers for each backing container type. Most files follow the libc++ pattern of a templated `test` body, a `constexpr bool test()` aggregator where applicable, and `main` invoking runtime checks plus conditional constexpr validation.

## Dependencies
Uses algorithms, concepts, `<flat_map>`, containers, `MinSequenceContainer.h`, `helpers.h`, and min_allocator. All tests are marked unsupported for C++03 through C++20 because `std::flat_map` is a C++23 library feature.

## Integration Points
Tests the escape hatch from the adaptor back to its underlying storage representation. The tests sit under the libc++ `std/containers/container.adaptors/flat.map` suite and integrate with lit feature gating, libc++ test allocators, synthetic iterators, and comparator fixtures.

## Risks
Extract must preserve key/value alignment and must not be callable on lvalues/const objects where ownership is not transferred. Because flat_map stores keys and mapped values in separate containers, regressions often appear as key/value desynchronization, incorrect iterator return positions, allocator propagation bugs, or overly broad overload participation.

## Test/Build Signals
C++23-only runtime and conditional constexpr. A passing signal is successful libc++ lit compilation/execution for this file under a C++23-or-newer configuration, with any noted availability or exception feature gates satisfied.
