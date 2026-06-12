# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/minmax_comp.pass.cpp

## Purpose
Tests comparator overload `std::minmax(a, b, comp)` with `std::greater<int>`.

## Important APIs/Data Structures
Uses `std::minmax`, `std::pair<const T&, const T&>`, `std::greater<int>`, and address comparisons.

## Control Flow
Equal and unequal pairs are checked in both argument orders. Under `greater`, the returned pair is comparator-relative minimum then maximum, corresponding to numeric larger then smaller.

## Dependencies
Includes `<algorithm>`, `<functional>`, `<utility>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Confirms comparator forwarding, reference preservation, and constexpr behavior for classic `minmax`.

## Risks
The reversed comparator can obscure expected numeric order; the address checks make tie behavior explicit.

## Test/Build Signals
Runtime assertions plus C++14+ constexpr `static_assert` checks.
