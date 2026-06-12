# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.find.last/ranges.find_last.pass.cpp

## Purpose
This test validates C++23 `std::ranges::find_last`, ensuring it returns a subrange starting at the last matching element.

## Important APIs/Data Structures
It probes `std::ranges::find_last` with `HasFindLastIt` and `HasFindLastR`, uses `std::ranges::subrange` returns, and covers projections, borrowed ranges, dangling, joined views, and trivially comparable element types.

## Control Flow
Static assertions reject non-forward iterators, invalid sentinels, non-ranges, and non-equality-comparable values. Runtime/constexpr helpers check simple matches, empty ranges, no match returning end, projection-based member selection, and projection call counts that differ for bidirectional versus forward-only paths.

## Dependencies
The file uses `<algorithm>`, `<array>`, `<cassert>`, `<memory>`, `<ranges>`, `<vector>`, plus `almost_satisfies_types.h`, `test_iterators.h`, and `type_algorithms.h`.

## Integration Points
It exercises the C++23 ranges additions and verifies libc++ optimization behavior across iterator categories and `views::join`.

## Risks
Risks include scanning only to the first match, mishandling subrange end values, over-invoking projections, and returning dangling incorrectly for temporary ranges.

## Test/Build Signals
Lit excludes C++20 and earlier. Success requires both runtime and `static_assert(test())` coverage, including borrowed subrange and dangling type checks.
