# Research: sources/llvm-project/libcxx/test/support/test.support/test_proxy.pass.cpp

## Purpose
Self-tests the `Proxy`, `ProxyIterator`, `ProxyRange`, and related iterator utilities from `test_iterators.h`.

## Important APIs/Data Structures
Exercises `Proxy<T>`, `ProxyIterator<Base>`, `ProxyRange`, `ProxySentinel`, iterator aliases, `MoveOnly`, `sentinel_wrapper`, `std::ranges::iter_move`, and `std::ranges::iter_swap`.

## Control Flow
The test validates proxy construction, conversion, assignment, const assignment, comparison, iterator category conformance, input/forward/bidirectional/random-access operations, range begin/end, move behavior, and swap behavior. `main` runs the test and also `static_assert`s it.

## Dependencies
Includes `MoveOnly.h`, `test_iterators.h`, `<cassert>`, `<iterator>`, and `<ranges>`. Unsupported before C++20.

## Integration Points
Protects the proxy-iterator machinery used by ranges algorithm tests to ensure implementations use `ranges::iter_move` and `ranges::iter_swap` instead of plain `std::move` or `swap`.

## Risks
The test intentionally asserts that plain `swap(*iter1, *iter2)` fails for proxy iterators; weakening `Proxy` could hide algorithm bugs.

## Test/Build Signals
Runtime assertions and `static_assert(test())` validate both normal execution and constant evaluation.
