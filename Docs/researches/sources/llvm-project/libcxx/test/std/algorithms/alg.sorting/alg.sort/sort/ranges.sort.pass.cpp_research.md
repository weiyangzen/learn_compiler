# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/sort/ranges.sort.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::sort` for iterator/sentinel and range overloads. It checks constraints, return type, comparator and projection use, `std::invoke` support, dangling return type, and proxy iterator compatibility.

## Important APIs/data structures
Important APIs are `std::ranges::sort(first, last, comp, proj)` and `std::ranges::sort(range, comp, proj)`. Concepts `HasSortIt` and `HasSortR` validate overload participation. `test_one` exercises return type `Iter`, sorted data equality, and end return through `base()`.

## Control flow
Constraint assertions reject bad random-access iterators, bad sentinels, non-copyable comparators, and const iterators. The iterator tests sort empty, short, duplicate, presorted, reverse-sorted, and repeating inputs through both overloads. Later blocks check `std::ranges::greater`, member projections, pointer-to-member comparator/projection invocation, dangling for temporary arrays, and `ProxyRange` sorting.

## Dependencies
Depends on `<algorithm>`, `<array>`, `<cassert>`, `<concepts>`, `<functional>`, `<ranges>`, `almost_satisfies_types.h`, and `test_iterators.h`. It is C++20-only.

## Integration points
It is the core ranges sorting conformance test for libc++ and shares constraints with related ranges sorting algorithms. Proxy iterator checks connect it to the broader robustness requirements for indirect access and `iter_swap` use.

## Risks
Risks include returning the wrong iterator, bypassing `std::invoke`, failing with non-common sentinels, ignoring projections, or using operations incompatible with proxy iterators. It does not measure `sort` complexity or adversarial quicksort behavior; the legacy `sort.pass.cpp` covers that separately.

## Test/build signals
Pass signals are constraint `static_assert`s, runtime `assert`s, and `static_assert(test())`.
