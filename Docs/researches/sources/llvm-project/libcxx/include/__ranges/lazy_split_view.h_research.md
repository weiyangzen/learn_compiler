# Research: sources/llvm-project/libcxx/include/__ranges/lazy_split_view.h

## Purpose
Implements `std::ranges::lazy_split_view` and `views::lazy_split`, a lazy range adaptor that exposes subranges split by a pattern while supporting input ranges when the pattern is a tiny range.

## Important APIs/Data Structures
`lazy_split_view<_View, _Pattern>` stores the base view, pattern view, and a `__non_propagating_cache<iterator_t<_View>>` for non-forward bases. It defines nested `__outer_iterator`, `__inner_iterator`, and an outer `value_type` view representing each split piece.

## Control Flow
`begin()` returns an outer iterator directly for forward ranges, or initializes the shared current iterator cache for input ranges. Advancing the outer iterator skips one delimiter: empty patterns split per element, tiny patterns use `ranges::find`, and longer patterns use `ranges::mismatch`. The inner iterator walks until it reaches end or detects the pattern at the current position.

## Dependencies
Depends on range access/concepts, `views::all`, `single_view`, `subrange`, `view_interface`, `range_adaptor`, `__non_propagating_cache`, `ranges::find`, `ranges::mismatch`, and iterator customization functions.

## Integration Points
Provides CTAD for range-pattern and range-element construction. `views::lazy_split` is a CPO plus pipeable closure using `std::__bind_back`. The adaptor participates in libc++ view pipelines and supplies `iter_move`/`iter_swap` for inner iterators.

## Risks
The input-range path mutates shared cached current state, so copying or interleaving iterators has the usual single-pass hazards. Empty-pattern and trailing-empty handling are delicate and can easily regress observable split results. The tiny-range constant-size constraint relies on `Pattern::size()` being usable as a constant.

## Test/Build Signals
Available only in C++20 and later. Useful tests include empty pattern, one-character pattern, multi-character pattern, trailing delimiter, input-only base, const forward base, pipeline syntax, `iter_move`, and `iter_swap`.
