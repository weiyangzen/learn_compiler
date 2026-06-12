# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_all_of.h

## Purpose

`ranges_all_of.h` implements the C++20 ranges CPO for `ranges::all_of`.

## Important APIs/Data Structures

`ranges::__all_of` offers iterator/sentinel and range overloads constrained by input iterator/range and indirect predicate requirements. Visible declarations/signals in this header include `__all_of`, `_Proj`, `move`.

## Control Flow

It forwards to `std::__all_of`, using `ranges::begin/end` for range inputs and preserving the projection.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/all_of.h` and support headers `__config`, `__functional/identity.h`, `__functional/invoke.h`, `__iterator/concepts.h`, `__iterator/projected.h`, `__ranges/access.h`, `__ranges/concepts.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It is the ranges facade over the shared predicate scan implementation.

## Risks

Short-circuit behavior and predicate/projection reference handling must match ranges requirements.

## Test/Build Signals

Tests should cover empty ranges, first false, all true, projections, move-only predicates where allowed, borrowed ranges, and constraints.
