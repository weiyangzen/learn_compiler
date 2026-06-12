# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.find.last/ranges.find_last_if_not.pass.cpp

## Purpose
This test validates C++23 `std::ranges::find_last_if_not`, the negated-predicate counterpart of `find_last_if`.

## Important APIs/Data Structures
The file uses `HasFindLastIfIt`, `HasFindLastIfPred`, and `HasFindLastIfR` concept probes, `std::ranges::subrange` return checks, and iterator wrappers from forward through contiguous plus raw pointers.

## Control Flow
Static assertions enforce forward-iterator, sentinel, range, and predicate constraints. The runtime/constexpr flow checks a last element satisfying the negated condition, empty ranges, no-match returning end, projection through a struct member, invocation counts, direct-reference projections, dangling temporaries, borrowed ranges, and reference category preservation with `NonConstComparable`.

## Dependencies
It includes `<algorithm>`, `<array>`, `<cassert>`, `<ranges>`, `almost_satisfies_types.h`, and `test_iterators.h`.

## Integration Points
It shares the same ranges result and iterator infrastructure as `ranges.find_last_if.pass.cpp`, but validates negated predicate semantics.

## Risks
Important risks are accidentally implementing positive predicate semantics, returning the first non-match, wrong call counts by iterator category, and mishandling borrowed/dangling returns.

## Test/Build Signals
Unsupported before C++23. Runtime assertions and `static_assert(test())` must both pass.
