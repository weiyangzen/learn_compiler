# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/min_comp.pass.cpp

## Purpose
Tests comparator overload `std::min(a, b, comp)` with `std::greater<int>`.

## Important APIs/Data Structures
Uses `std::min`, `std::greater<int>`, integer references, and address identity assertions.

## Control Flow
The test checks equal and unequal pairs in both argument orders. Under `greater`, the comparator-relative minimum is the numeric larger value.

## Dependencies
Includes `<algorithm>`, `<functional>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Confirms comparator forwarding and first-argument tie behavior for classic `min`.

## Risks
Coverage is limited to one comparator and scalar values.

## Test/Build Signals
Runtime assertions plus C++14+ `static_assert` checks.
