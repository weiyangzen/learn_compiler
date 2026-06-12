# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.merge/merge_comp.pass.cpp

## Purpose
Tests comparator overload `std::merge(..., comp)`.

## Important APIs/Data Structures
Uses `std::merge`, type-provided comparator `T::Comparator`, iterator adapters, output iterator adapters, and test value types from sortable helpers.

## Control Flow
`test4` merges two sorted ranges under the comparator in both argument orders, verifies exact output, and checks the returned output iterator. Template layers enumerate input and output iterator categories.

## Dependencies
Includes libc++ iterator and macro helpers plus local sortable test support through included headers.

## Integration Points
Checks comparator-aware classic merge behavior across input/output iterator combinations and constexpr-capable execution.

## Risks
Correctness depends on the input arrays being sorted according to `T::Comparator`. The compact fixed arrays provide limited coverage for stability and long-tail lengths.

## Test/Build Signals
Runtime assertions execute for all template instantiations; C++20 adds `static_assert(test())`.
