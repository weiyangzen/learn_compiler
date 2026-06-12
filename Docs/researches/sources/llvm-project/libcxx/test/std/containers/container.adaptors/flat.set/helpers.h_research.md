# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.set/helpers.h

## Purpose
This helper header covers shared flat-set exception and invariant helpers. It is scoped to the C++ standard-library container-adaptor tests visible in this source file and focuses on the behavior of the named overloads rather than implementation internals.

## Important APIs/data structures
Primary API surface: `check_invariant`, `test_emplace_exception_guarantee`, `test_insert_range_exception_guarantee`, and `test_erase_exception_guarantee`. Local declarations found in the file include functions/templates `check_invariant`, `test_emplace_exception_guarantee`, `test_insert_range_exception_guarantee`, `test_erase_exception_guarantee`. Assertion and type-check signals include `assert` x6, `LIBCPP_ASSERT` x5, `LIBCPP_STATIC_ASSERT` x2.

## Control flow
helper templates construct test flat sets with strong and weak exception-guarantee containers, invoke caller-provided operations, catch injected failures, and assert sorted/unique invariants plus libc++-specific size behavior. The usual pattern is to create one or more adaptor instances, perform the targeted operation or construction path, then verify sorted/unique content, iterator positions, comparator behavior, allocator/resource state, or concept/type conformance. Files with `test_one` fan out the same scenario over `std::vector`, `std::deque` when constexpr support allows it, `MinSequenceContainer`, and allocator-specialized containers.

## Dependencies
standard headers `algorithm`, `cassert`, `string`, `vector`, `flat_set`; test support `../flat_helpers.h`, `test_allocator.h`, `test_macros.h`. These dependencies are all test-local or standard-library dependencies included by the listed source file; no broader project scan is required to understand the direct test contract.

## Integration points
The file integrates with the libc++ test suite through lit annotations, `test_macros.h`, assertion macros, allocator/comparator helper types, and the C++ standard headers under test. For flat-set tests, the main integration point is the `std::flat_set` adaptor contract: sorted unique storage backed by configurable key containers, comparator-aware equivalence, allocator propagation, and libc++ invariant/debug hooks where `LIBCPP_ASSERT` appears. For helper headers, downstream listed tests include the header to share synthetic containers, transparent comparators, move-only values, and exception-safety probes.

## Risks
sorted-unique tag cases rely on caller preconditions; changing validation or debug assertions can alter expected behavior transparent overload coverage is sensitive to SFINAE constraints and accidental conversions allocator propagation and resource identity are observable and must not be simplified away exception tests encode libc++-specific recovery behavior such as clearing unsafe containers after invariant loss Changes to the underlying standard wording, feature-test availability, or test-support helpers can require coordinated updates to expected types, overload participation, and constexpr/debug assertion branches.

## Test/build signals
libc++ `.pass.cpp` test with `main`/constexpr test entry where present exception-specific paths are compiled out when `TEST_HAS_NO_EXCEPTIONS` is defined uses libc++ debug assertions/invariant probes, so debug-mode behavior is part of the signal Direct evidence in this file: 124 lines, 8 includes, and assertion/type-check usage summarized above.
