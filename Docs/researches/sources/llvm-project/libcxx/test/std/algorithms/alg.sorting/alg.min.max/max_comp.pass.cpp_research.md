# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/max_comp.pass.cpp

## Purpose
Tests `std::max(a, b, comp)` with `std::greater<int>`, verifying reversed ordering and reference tie behavior.

## Important APIs/Data Structures
Uses `std::max`, `std::greater<int>`, integer variables, and address-based helper assertions.

## Control Flow
Equal and unequal pairs are checked in both argument orders. With `greater`, the numerical smaller value is selected as the maximum under comparator semantics.

## Dependencies
Uses `<algorithm>`, `<functional>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Confirms comparator forwarding and first-argument tie selection for classic `max`.

## Risks
Coverage is limited to a stateless standard comparator and `int` values.

## Test/Build Signals
Runtime assertions plus C++14+ constexpr `static_assert` coverage.
