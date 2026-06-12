# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat_helpers.h

## Purpose
This helper header covers shared support types for flat container adaptor tests. It is scoped to the C++ standard-library container-adaptor tests visible in this source file and focuses on the behavior of the named overloads rather than implementation internals.

## Important APIs/data structures
Primary API surface: `CopyOnlyVector`, `SillyReserveVector`, `Transparent`, `TransparentComparator`, `NonTransparentComparator`, `Moveable`, `EmplaceUnsafeContainer`, `ThrowOnEraseContainer`, and `ThrowOnMoveContainer`. Local declarations found in the file include types `CopyOnlyVector`, `SillyReserveVector`, `Transparent`, `TransparentComparator`, `NonTransparentComparator`, `NoDefaultCtr`, `Moveable`, `EmplaceUnsafeContainer`. Assertion and type-check signals include compile/type formation is the primary signal; no runtime assertion macro is used.

## Control flow
types intentionally alter copy/move/reserve/compare/erase/emplace behavior so flat-set tests can check constraints, transparent lookup, move-only values, allocator-sensitive behavior, and exception recovery. The usual pattern is to create one or more adaptor instances, perform the targeted operation or construction path, then verify sorted/unique content, iterator positions, comparator behavior, allocator/resource state, or concept/type conformance. Files with `test_one` fan out the same scenario over `std::vector`, `std::deque` when constexpr support allows it, `MinSequenceContainer`, and allocator-specialized containers.

## Dependencies
standard headers `cstdint`, `vector`; test support `test_macros.h`. These dependencies are all test-local or standard-library dependencies included by the listed source file; no broader project scan is required to understand the direct test contract.

## Integration points
The file integrates with the libc++ test suite through lit annotations, `test_macros.h`, assertion macros, allocator/comparator helper types, and the C++ standard headers under test. For flat-set tests, the main integration point is the `std::flat_set` adaptor contract: sorted unique storage backed by configurable key containers, comparator-aware equivalence, allocator propagation, and libc++ invariant/debug hooks where `LIBCPP_ASSERT` appears. For helper headers, downstream listed tests include the header to share synthetic containers, transparent comparators, move-only values, and exception-safety probes.

## Risks
transparent overload coverage is sensitive to SFINAE constraints and accidental conversions exception tests encode libc++-specific recovery behavior such as clearing unsafe containers after invariant loss Changes to the underlying standard wording, feature-test availability, or test-support helpers can require coordinated updates to expected types, overload participation, and constexpr/debug assertion branches.

## Test/build signals
libc++ `.pass.cpp` test with `main`/constexpr test entry where present exception-specific paths are compiled out when `TEST_HAS_NO_EXCEPTIONS` is defined Direct evidence in this file: 195 lines, 3 includes, and assertion/type-check usage summarized above.
