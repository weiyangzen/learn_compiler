# Research: sources/llvm-project/libcxx/test/std/algorithms/robust_against_adl_on_new.pass.cpp

## Purpose
This test verifies that selected classic algorithms do not accidentally use placement `operator new` found by ADL for the element type. It deletes `operator new(std::size_t, A*)` and then runs sorting/partitioning algorithms on `A` arrays.

## Important APIs/data structures
Important pieces are struct `A`, its `operator<`, static predicate `isEven`, and the deleted placement new overload taking `A*`. Tested APIs include `std::sort`, `std::partition`, `std::stable_sort`, `std::stable_partition`, and `std::inplace_merge` with and without comparators.

## Control flow
`test` creates a four-element `A` array and runs non-allocating algorithms unconditionally. Algorithms that may need C++26 constexpr support or runtime evaluation are guarded by `TEST_STD_AT_LEAST_26_OR_RUNTIME_EVALUATED`. `main` executes `test` and, in C++20 and later, also constant-evaluates it.

## Dependencies
Depends on `<algorithm>`, `<functional>`, and `test_macros.h`. There are no lit standard-version restrictions; macro guards handle constexpr availability.

## Integration points
This file targets a narrow ADL robustness issue in algorithms that might construct temporary buffers or otherwise name placement new. It ensures implementation internals do not accidentally select a deleted user overload.

## Risks
Failures can appear as compile errors rather than runtime assertion failures. The tested algorithm set is limited to sort/partition/merge operations where placement-new lookup risk is relevant.

## Test/build signals
Pass signals are successful runtime execution and C++20 `static_assert(test())`.
