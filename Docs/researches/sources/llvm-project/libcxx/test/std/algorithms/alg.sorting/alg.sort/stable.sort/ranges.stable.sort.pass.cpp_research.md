# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/stable.sort/ranges.stable.sort.pass.cpp

## Purpose
This C++20/C++26-aware ranges test validates `std::ranges::stable_sort` for iterator/sentinel and range overloads. It covers constraints, return type, stable ordering, custom comparator, projections, `std::invoke`, dangling temporaries, and proxy iterators.

## Important APIs/data structures
Key APIs are `std::ranges::stable_sort(first, last, comp, proj)` and `std::ranges::stable_sort(range, comp, proj)`. Concepts `HasStableSortIt` and `HasStableSortR` validate overload constraints. The `OrderedValue` local type records original order for stability checks.

## Control flow
Constraint assertions reject invalid random-access iterators, sentinels, non-copyable comparators, and non-sortable const iterators. Iterator helpers test standard sequence shapes through both overloads. `test` then verifies stable ordering for duplicate values, descending stable sorting, member projections, pointer-to-member comparator/projection invocation, dangling return from temporary arrays, and `ProxyRange` support.

## Dependencies
Depends on ranges/concepts/algorithm headers, `almost_satisfies_types.h`, `test_iterators.h`, and `test_macros.h`. `TEST_CONSTEXPR_CXX26` and `TEST_STD_VER >= 26` gate constexpr stable-sort checks.

## Integration points
This is the ranges counterpart to classic stable-sort tests and exercises shared ranges return/dangling/proxy infrastructure. It is important for C++26 constexpr stable sort evolution.

## Risks
Risks include accidentally using unstable `sort`, returning the wrong end iterator, not using `std::invoke`, or failing in pre-C++26 constexpr modes. Proxy iterator support also stresses correct use of iterator customization points.

## Test/build signals
Runtime assertions always run. `static_assert(test())` is enabled only in C++26 and later, matching the standard's constexpr availability.
