# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_any_of.h

## Purpose

`ranges_any_of.h` implements the C++20 ranges CPO for `ranges::any_of`.

## Important APIs/Data Structures

`ranges::__any_of` has iterator/sentinel and range overloads plus `inline constexpr any_of`. Visible declarations/signals in this header include `__any_of`, `_Proj`, `move`.

## Control Flow

It forwards to `std::__any_of` and returns as soon as the predicate succeeds.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/any_of.h` and support headers `__config`, `__functional/identity.h`, `__iterator/concepts.h`, `__iterator/projected.h`, `__ranges/access.h`, `__ranges/concepts.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It exposes classic predicate scanning through ranges syntax and concepts.

## Risks

Predicate defaults, projection forwarding, and correct participation for input ranges are the main risks.

## Test/Build Signals

Tests should cover empty ranges, first/last true, all false, projections, range and iterator overloads, and constraint failures.
