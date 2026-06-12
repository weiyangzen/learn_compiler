# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.all_of/all_of.pass.cpp

## Purpose
This test validates legacy `std::all_of` with input iterators and a simple even-number predicate.

## Important APIs/Data Structures
The API under test is `std::all_of(first,last,pred)`. `test1` is a constexpr-capable function object returning whether an integer is even.

## Control Flow
`main` checks that an all-even range returns true, a mixed range returns false, and empty ranges return true. `test_constexpr()` repeats positive and negative cases for C++20 constexpr mode.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<iterator>`, and helper headers `test_macros.h` and `test_iterators.h`.

## Integration Points
The file covers the classic non-policy, non-ranges all-of overload.

## Risks
Short-circuit call counts are not checked; only final boolean results are asserted.

## Test/Build Signals
Runtime assertions always run. `static_assert(test_constexpr())` is enabled when `TEST_STD_VER > 17`.
