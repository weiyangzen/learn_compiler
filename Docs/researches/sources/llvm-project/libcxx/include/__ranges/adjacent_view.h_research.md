# Research: sources/llvm-project/libcxx/include/__ranges/adjacent_view.h

## Purpose
Implements the C++23 `views::adjacent<N>` and `views::pairwise` adaptors, yielding overlapping tuples of adjacent elements from a forward range.

## Important APIs/Data Structures
`adjacent_view<_View, _Np>` stores `_View __base_` and has nested `__iterator` and `__sentinel`. Iterators store `array<iterator_t<_Base>, _Np> __current_`; dereference returns a tuple of references using tuple transform.

## Control Flow
`begin` initializes an array of iterators by repeatedly advancing from the first element up to `N - 1`. `end` returns either an iterator positioned so the last current iterator equals the end for common ranges, or a sentinel holding the end. Iterator movement increments or decrements all stored iterators together, and random-access operations shift them by the same offset.

## Dependencies
Uses iterator concepts and operations, tuple transform, arrays, tuples, range CPOs, `views::all_t`, `empty_view`, `enable_borrowed_range`, range adaptor closure support, and `size`.

## Integration Points
`adjacent_transform_view` depends on its iterator internals through `__adjacent_view_iter_access`. The `views::pairwise` alias is `adjacent<2>`, and `enable_borrowed_range` propagates from the base view.

## Risks
Correctness depends on keeping every stored iterator synchronized and using the last iterator for equality and distance. `N == 0` is handled only in the adaptor CPO by returning `empty_view<tuple<>>`; the class itself requires `N > 0`. Bidirectional end construction must not move before begin on short ranges.

## Test/Build Signals
Tests should cover short ranges smaller than `N`, exact-size ranges, forward, bidirectional, and random-access bases, const iteration, sized ranges, borrowed propagation, `pairwise`, `iter_move`, and `iter_swap`.
