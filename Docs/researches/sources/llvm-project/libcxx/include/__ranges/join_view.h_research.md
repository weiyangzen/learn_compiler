# Research: sources/llvm-project/libcxx/include/__ranges/join_view.h

## Purpose
Implements `views::join`, flattening a range of ranges into a single view.

## Important APIs/Data Structures
`join_view<_View>` stores `_View __base_`, optional outer iterator cache for non-forward bases, and optional inner range cache for prvalue inner ranges. Its iterator stores a parent pointer, optional outer iterator, and optional inner iterator; sentinel stores outer end. It also specializes segmented iterator traits for optimized iteration over random-access common joins.

## Control Flow
`begin` creates or caches an outer iterator and constructs a join iterator. The iterator's `__satisfy` skips empty inner ranges, caching prvalue inner ranges when necessary. Increment advances the inner iterator and moves to the next non-empty inner range at inner end. Bidirectional decrement walks backward across empty inner ranges when the required common bidirectional conditions hold.

## Dependencies
Uses range access and concepts, `views::all`, `ranges::empty`, non-propagating cache, view interface, iterator move/swap, iterator-with-data, segmented iterator support, optional, and `std::__as_lvalue`.

## Integration Points
Exposed as `ranges::views::join`. Other algorithms can use the segmented iterator traits specialization for optimized traversal when category constraints are met.

## Risks
Single-pass outer ranges and prvalue inner ranges rely on caches with strict lifetime rules. Skipping empty inner ranges is a key correctness path for begin, increment, decrement, and segmented compose. Iterator equality is only available under glvalue-forward conditions.

## Test/Build Signals
Tests should cover lvalue and prvalue inner ranges, empty inner ranges, input and forward outers, bidirectional joins, common and non-common ends, iter_move/iter_swap, segmented iterator optimization constraints, and pipe syntax.
