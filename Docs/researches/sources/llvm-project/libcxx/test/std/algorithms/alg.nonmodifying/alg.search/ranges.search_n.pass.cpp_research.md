# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.search/ranges.search_n.pass.cpp

## Purpose
This C++20 test validates `std::ranges::search_n`, which finds the first run of `count` values matching a target under optional predicate/projection.

## Important APIs/Data Structures
It exercises iterator/sentinel and range overloads of `std::ranges::search_n`. Important constructs are `HasSearchNIt`, `HasSearchNR`, `std::ranges::subrange`, sentinel wrappers, and libc++ forward through contiguous iterator wrappers.

## Control Flow
Concept checks reject non-forward iterators, invalid sentinels, invalid ranges, and indirectly incomparable types. Runtime/constexpr checks cover single-element matches, front/back matches, no match, full-range match, count larger than range, zero count, empty range, first-match selection among repeated runs, custom predicate, custom projection, dangling results, and borrowed ranges.

## Dependencies
Dependencies are `<algorithm>`, `<array>`, `<ranges>`, `<cassert>`, `almost_satisfies_types.h`, and `test_iterators.h`. The test is gated to C++20 and later.

## Integration Points
The file covers the ranges counterpart of classic `search_n` and confirms libc++ returns `subrange`/`borrowed_subrange_t` consistently for iterator and range calls.

## Risks
Small hand-built arrays do not stress long-run performance. Because `count` is supplied as an iterator difference type in the standard API, unusual signed or proxy count conversions are not deeply explored here.

## Test/Build Signals
Passing signals include correct returned subrange boundaries, compile-time constraint enforcement, correct zero-count behavior at `first`, projection/predicate invocation, dangling for temporary ranges, borrowed iterator preservation, and constexpr success.
