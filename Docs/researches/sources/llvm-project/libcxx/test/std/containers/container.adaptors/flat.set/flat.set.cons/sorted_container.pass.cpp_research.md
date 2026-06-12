# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.set/flat.set.cons/sorted_container.pass.cpp

## Purpose
This libc++ runtime/constexpr conformance test covers sorted-unique container constructors for `std::flat_set`. It is scoped to the C++ standard-library container-adaptor tests visible in this source file and focuses on the behavior of the named overloads rather than implementation internals.

## Important APIs/data structures
Primary API surface: `std::sorted_unique_t`, direct key-container adoption, custom comparators, allocators, and move-only values. Local declarations found in the file include functions/templates `test`, `main`. Assertion and type-check signals include `assert` x25, `static_assert` x9.

## Control flow
pass already sorted unique containers to constructors, assert no reordering beyond comparator expectations, and verify allocator/comparator preservation. The usual pattern is to create one or more adaptor instances, perform the targeted operation or construction path, then verify sorted/unique content, iterator positions, comparator behavior, allocator/resource state, or concept/type conformance. Files with `test_one` fan out the same scenario over `std::vector`, `std::deque` when constexpr support allows it, `MinSequenceContainer`, and allocator-specialized containers.

## Dependencies
standard headers `deque`, `flat_set`, `functional`, `vector`; test support `min_allocator.h`, `MoveOnly.h`, `test_allocator.h`, `test_iterators.h`, `test_macros.h`, `../../../test_compare.h`. These dependencies are all test-local or standard-library dependencies included by the listed source file; no broader project scan is required to understand the direct test contract.

## Integration points
The file integrates with the libc++ test suite through lit annotations, `test_macros.h`, assertion macros, allocator/comparator helper types, and the C++ standard headers under test. For flat-set tests, the main integration point is the `std::flat_set` adaptor contract: sorted unique storage backed by configurable key containers, comparator-aware equivalence, allocator propagation, and libc++ invariant/debug hooks where `LIBCPP_ASSERT` appears. For helper headers, downstream listed tests include the header to share synthetic containers, transparent comparators, move-only values, and exception-safety probes.

## Risks
sorted-unique tag cases rely on caller preconditions; changing validation or debug assertions can alter expected behavior allocator propagation and resource identity are observable and must not be simplified away constexpr coverage depends on standard-version feature availability, especially deque constexpr support Changes to the underlying standard wording, feature-test availability, or test-support helpers can require coordinated updates to expected types, overload participation, and constexpr/debug assertion branches.

## Test/build signals
lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20` libc++ `.pass.cpp` test with `main`/constexpr test entry where present C++26 constexpr checks are enabled through `static_assert(test())` or `TEST_CONSTEXPR_CXX26` Direct evidence in this file: 162 lines, 10 includes, and assertion/type-check usage summarized above.
