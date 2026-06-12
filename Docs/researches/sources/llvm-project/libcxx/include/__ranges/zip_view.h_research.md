# Research: sources/llvm-project/libcxx/include/__ranges/zip_view.h

## Purpose
Implements C++23 `std::ranges::zip_view` and `views::zip`, combining multiple ranges into a range of tuples.

## Important APIs/Data Structures
`zip_view<_Views...>` stores a tuple of views. Nested `__iterator` stores a tuple of iterators; nested `__sentinel` stores a tuple of sentinels. Helpers implement tuple foreach, tuple zip transform, any-equals, common-range detection, and product-iterator traits.

## Control Flow
`begin()` transforms each view to its begin iterator. `end()` returns a sentinel if the zipped range is not common, an offset iterator for random-access sized ranges, or an iterator tuple of ends. Iterator increment/decrement/arithmetic operate elementwise. Equality for non-bidirectional zip iterators succeeds when any underlying iterator reaches its counterpart, making iteration stop at the shortest range.

## Dependencies
Uses tuple utilities, range access/concepts, `empty_view`, `ranges::min`, iterator customization, product iterator support, comparison concepts, `views::all`, and borrowed-range support.

## Integration Points
`views::zip()` with no ranges returns `empty_view<tuple<>>`; otherwise it returns `zip_view<all_t<...>>`. `zip_transform_view` depends on internal access hooks for dereferencing component iterators.

## Risks
Shortest-range termination drives equality, distance, and size behavior. Difference calculations choose the minimum absolute underlying distance. Common-range detection combines several standard cases and can affect end type and algorithm dispatch.

## Test/Build Signals
Available only in C++23 and later. Tests should cover zero and nonzero ranges, different lengths, input/forward/bidirectional/random-access categories, sized/common ends, tuple references, `iter_move`, `iter_swap`, borrowed propagation, and product iterator integration.
