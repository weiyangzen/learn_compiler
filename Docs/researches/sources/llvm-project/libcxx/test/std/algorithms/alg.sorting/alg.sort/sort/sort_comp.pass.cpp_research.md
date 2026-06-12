# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/sort/sort_comp.pass.cpp

## Purpose
This legacy test verifies `std::sort` with a comparator. It covers descending integer sorting via `std::greater` and sorting move-only smart pointers by pointed-to value.

## Important APIs/data structures
Key APIs are `std::sort(first, last, comp)`, `std::greater<int>`, and the custom `indirect_less` comparator template that dereferences pointer-like values. The C++11 section uses `std::vector<std::unique_ptr<int>>`.

## Control flow
`main` fills a 1000-element integer vector, sorts it descending, reverses it, and asserts ascending sortedness. In C++11 and later, it fills a vector of unique pointers, sorts with `indirect_less`, verifies comparator sortedness, and checks the first pointed-to values.

## Dependencies
Depends on `<algorithm>`, `<functional>`, `<vector>`, `<cassert>`, `<cstddef>`, `<memory>`, and `test_macros.h`. The unique pointer coverage is gated by `TEST_STD_VER >= 11`.

## Integration points
This is a focused comparator-forwarding test for the classic sort overload and a regression guard for move-only element support in comparator-based sorting.

## Risks
It is intentionally narrower than `sort.pass.cpp`: it does not cover many data patterns or constexpr behavior. Comparator bugs that only appear for non-transitive or stateful comparators are outside scope.

## Test/build signals
Runtime success is assertion-based. There are no lit `UNSUPPORTED` annotations, so the test participates broadly with feature-gated C++11 coverage.
