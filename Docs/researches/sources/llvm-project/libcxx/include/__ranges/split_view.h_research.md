# Research: sources/llvm-project/libcxx/include/__ranges/split_view.h

## Purpose
Implements `std::ranges::split_view` and `views::split`, splitting a forward range by a forward pattern into subranges.

## Important APIs/Data Structures
`split_view<_View, _Pattern>` stores base, pattern, and a non-propagating cache of the first delimiter subrange. Its nested `__iterator` tracks current subrange start, next delimiter, and trailing-empty state; `__sentinel` stores the base end.

## Control Flow
`__find_next` searches from a position using `ranges::search`, with special handling for empty patterns. `begin()` computes/caches the first delimiter. Iterator increment moves from current piece to after the delimiter, computes the next delimiter, and records a trailing empty piece when the delimiter ends at base end.

## Dependencies
Uses `ranges::search`, range concepts/access, `views::all`, `single_view`, `subrange`, `__non_propagating_cache`, `view_interface`, range adaptor closure, and equality comparison support.

## Integration Points
Provides CTAD for pattern range and single element pattern. `views::split` supports direct call and pipeable partial application.

## Risks
Trailing empty handling and empty-pattern advancement are common regression points. Because it requires forward ranges, using it where lazy input splitting is needed should route to `lazy_split_view` instead.

## Test/Build Signals
Available in C++20 and later. Tests should cover empty pattern, single element delimiter, multi-element delimiter, trailing delimiter, no delimiter, common and non-common bases, cached begin behavior, and pipeline syntax.
