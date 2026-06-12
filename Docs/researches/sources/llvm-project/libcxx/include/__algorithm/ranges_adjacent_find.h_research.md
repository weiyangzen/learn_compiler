# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_adjacent_find.h

## Purpose

`ranges_adjacent_find.h` implements the C++20 ranges customization point object for `ranges::adjacent_find`.

## Important APIs/Data Structures

`ranges::__adjacent_find` has iterator/sentinel and range overloads constrained by `forward_iterator`, predicates, and projections, then exposes `inline constexpr adjacent_find`. Visible declarations/signals in this header include `__adjacent_find`, `_Proj`, `move`.

## Control Flow

Both overloads forward to `std::__adjacent_find` with moved iterators and supplied predicate/projection.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/adjacent_find.h` and support headers `__config`, `__functional/identity.h`, `__functional/ranges_operations.h`, `__iterator/concepts.h`, `__iterator/projected.h`, `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/dangling.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It adapts the classic projected implementation to ranges call syntax and borrowed iterator behavior.

## Risks

Constraint correctness and projection/predicate forwarding are the main risks; result type must work with borrowed and non-borrowed ranges.

## Test/Build Signals

Tests should cover iterator and range overloads, projections, custom predicates, dangling behavior, empty/singleton ranges, and constexpr execution.
