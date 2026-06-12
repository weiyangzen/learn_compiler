# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.any_of/any_of.pass.cpp

## Purpose
This test validates legacy `std::any_of` with input iterators and a simple even-number predicate.

## Important APIs/Data Structures
The API under test is `std::any_of(first,last,pred)`. `test1` is a constexpr-capable predicate checking `i % 2 == 0`.

## Control Flow
`main` checks ranges where some values match, a mixed range with at least one match, a no-match odd range, and empty ranges returning false. `test_constexpr()` covers true and false constexpr examples.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<iterator>`, and helper headers `test_macros.h` and `test_iterators.h`.

## Integration Points
The file is the classic non-policy, non-ranges any-of test.

## Risks
It does not verify short-circuit counts or predicate side effects.

## Test/Build Signals
Runtime assertions always run. C++20 constexpr support is checked with `static_assert(test_constexpr())`.
