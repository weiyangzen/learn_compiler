# Research: sources/llvm-project/libcxx/test/std/algorithms/ranges_robust_against_proxy_iterators.pass.cpp

## Purpose
This C++20 robustness test verifies that ranges algorithms work with proxy iterators. It ensures implementations use iterator customization points such as `iter_swap` and avoid assuming dereference returns real lvalue references.

## Important APIs/data structures
Important test support types are `ProxyRange`, `ProxyIterator`, and `Proxy<T>` from `test_iterators.h`, plus `MoveOnly`. Helper overloads `test` and `test_mid` call both iterator/sentinel and range overloads. `run_tests<T>` is instantiated for `int` and `MoveOnly`.

## Control flow
For each `T`, `run_tests` creates proxy input and output ranges, predicates, generators, proxy-wrapped values, and middle iterators. It invokes a broad list of `std::ranges` algorithms including predicates, search, sortedness, heap, copy/move, transform, replace, set algorithms, remove/reverse/rotate/shuffle/sample, sort/stable_sort/partial_sort/nth_element, heap operations, permutations, and shifts where available. Copy-only operations are conditionally skipped for non-copyable `T`.

## Dependencies
Depends on `<algorithm>`, `<numeric>`, `<array>`, `<concepts>`, `<initializer_list>`, `<iterator>`, `<memory>`, `<random>`, `<ranges>`, `MoveOnly.h`, `test_iterators.h`, and `test_macros.h`. It is disabled before C++20.

## Integration points
This file is a broad integration test for ranges algorithm internals against proxy-reference iterators, a common source of subtle algorithm bugs.

## Risks
The test mostly checks that calls compile and run without assertion failures; it does not validate every output value for every algorithm. Coverage is gated for non-constexpr algorithms and standard-version features.

## Test/build signals
Pass requires runtime completion and `static_assert(test_all())`.
