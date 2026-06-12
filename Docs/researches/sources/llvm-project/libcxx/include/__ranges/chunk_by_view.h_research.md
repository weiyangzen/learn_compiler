# Research: sources/llvm-project/libcxx/include/__ranges/chunk_by_view.h

## Purpose
Implements C++23 `views::chunk_by`, grouping consecutive elements into subranges while a binary predicate remains true for adjacent elements.

## Important APIs/Data Structures
`chunk_by_view<_View, _Pred>` stores `_View __base_`, `__movable_box<_Pred> __pred_`, and a cached begin iterator. Its nested iterator stores parent pointer, current chunk start, and next chunk boundary; dereference returns `subrange<iterator_t<_View>>`.

## Control Flow
`__find_next` uses `ranges::adjacent_find` with a negated predicate to find the first boundary after the current iterator. `begin` caches the first boundary and returns an iterator over the first chunk. Increment moves current to next and computes a new boundary; bidirectional decrement uses `reverse_view` and `subrange` to locate the previous boundary.

## Dependencies
Uses `ranges_adjacent_find`, assertions, bind-back, invoke, default sentinel, `views::all`, movable boxes, non-propagating cache, reverse view, subrange, and range adaptor infrastructure.

## Integration Points
Exposed as `ranges::views::chunk_by`, with both direct and pipeable predicate-only forms. It relies on `subrange` as the yielded chunk type.

## Risks
Predicate storage can be disengaged after failed assignment, so begin and search helpers assert validity. Boundary search must handle empty ranges and end iterators without stepping past valid positions. No borrowed-range specialization appears in this header, so lifetime behavior follows normal view ownership rather than borrowed propagation.

## Test/Build Signals
Tests should cover empty ranges, single-element chunks, all-one chunk, all-singleton chunks, bidirectional reverse movement, predicate-only pipe syntax, move-only predicates if supported by movable box, and assertions for invalid predicate state.
