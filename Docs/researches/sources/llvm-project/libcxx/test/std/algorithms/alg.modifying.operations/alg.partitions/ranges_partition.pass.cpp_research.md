# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.partitions/ranges_partition.pass.cpp

## Purpose
C++20 ranges conformance test for `std::ranges::partition` iterator/sentinel and range overloads, including constraints, projections, return type, and partition postconditions.

## Important APIs/Data Structures
`std::ranges::partition`, `std::ranges::subrange`, `std::ranges::all_of`, concept probes `HasPartitionIt`/`HasPartitionR`, `UnaryPred`, `std::identity`, custom iterator/sentinel wrappers, and almost-satisfies negative types.

## Control Flow
Compile-time concept checks reject invalid iterator, sentinel, predicate, and range shapes. `test_one` copies an input array, partitions it through iterator/sentinel and range overloads, checks the returned `subrange<Iter>` boundary, and validates true and false partitions. Iterator matrices cover forward, bidirectional, random-access, contiguous, const, raw pointer, and sentinel-wrapper combinations; projection tests use negating projections.

## Dependencies
Uses `<algorithm>`, `<array>`, `<concepts>`, `<functional>`, `<ranges>`, `almost_satisfies_types.h`, and `test_iterators.h`. It is gated out before C++20.

## Integration Points
Exercises the ranges algorithm customization surface and result type used by libc++'s C++20 algorithm suite. It complements the classic `partition.pass.cpp` and projection-specific paths.

## Risks
Risks include accepting ill-formed overloads, returning the wrong subrange, mishandling sentinels, or ignoring projections. Because partition is unstable, the test checks membership and boundary rather than final order.

## Test/Build Signals
`static_assert` concept probes catch constraint regressions. Runtime and constexpr-style `assert`s in `test()` validate behavior; the file has `UNSUPPORTED` for pre-C++20 modes.
