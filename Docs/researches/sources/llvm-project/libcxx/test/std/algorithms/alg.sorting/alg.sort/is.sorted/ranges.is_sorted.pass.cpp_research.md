# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/is.sorted/ranges.is_sorted.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::is_sorted` for iterator/sentinel and range overloads. It checks constraints, return type, comparator use, projection use, empty and singleton behavior, and dangling-safe invocation on temporaries.

## Important APIs/data structures
Key APIs are `std::ranges::is_sorted(first, last, comp, proj)` and `std::ranges::is_sorted(range, comp, proj)`. The file defines `HasIsSortedIt` and `HasIsSortedR` concepts for SFINAE coverage, a `HasNoComparator` sentinel type, and `test_iterators<Iter, Sent>` for runtime and constexpr checks.

## Control flow
Constraint checks run first through `static_assert`s against invalid forward iterators, sentinels, and non-comparable element types. `test_iterators` then runs both overload forms over failing and passing sequences, comparator-driven descending input, empty arrays, and one-element arrays. `test` expands this over forward, bidirectional, random-access, contiguous, raw, and const raw iterators, then checks member projection and temporary range use.

## Dependencies
Depends on `<algorithm>`, `<array>`, `<cassert>`, `<concepts>`, `<functional>`, `<ranges>`, plus `almost_satisfies_types.h` and `test_iterators.h`. It is C++20-only by lit annotations.

## Integration points
This test sits at the ranges algorithm boundary and verifies that libc++ exposes exactly the constrained overloads required by the standard. It also ensures `std::invoke`-style projection handling reaches the sortedness comparison path.

## Risks
Potential failure areas include over-accepting invalid iterators, returning a non-`bool` type, ignoring projections, and mishandling sentinels. The data coverage is representative but small, so performance and long-range early-exit behavior are not measured.

## Test/build signals
Success requires compilation of the negative and positive constraint `static_assert`s, runtime `assert`s, and `static_assert(test())` constexpr evaluation.
