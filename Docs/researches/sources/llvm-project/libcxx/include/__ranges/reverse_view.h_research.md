# Research: sources/llvm-project/libcxx/include/__ranges/reverse_view.h

## Purpose
Implements `std::ranges::reverse_view` and `views::reverse`, adapting bidirectional views to iterate backward.

## Important APIs/Data Structures
`reverse_view<_View>` stores the base view and conditionally a `__non_propagating_cache<reverse_iterator<iterator_t<_View>>>` when computing begin is not guaranteed O(1). It derives from `view_interface`.

## Control Flow
`begin()` returns `make_reverse_iterator(end(base))`, caching the result for non-random-access non-common bases. `end()` returns `make_reverse_iterator(begin(base))`. `views::reverse` unwraps an existing `reverse_view`, unwraps reversed `subrange`s, or constructs a new `reverse_view`.

## Dependencies
Uses `reverse_iterator`, `ranges::next`, range access/concepts, `views::all`, `subrange`, size CPO, borrowed-range support, range adaptor support, and non-propagating cache.

## Integration Points
Provides CTAD and borrowed-range propagation. The CPO is pipeable and optimized to avoid nesting `reverse_view<reverse_view<T>>` and to restore original iterator subranges.

## Risks
The cache is required for amortized O(1) begin on sentinel-based bidirectional ranges. Reverse-subrange unwrapping must preserve sized versus unsized kind. Const overloads depend on const common-range capability.

## Test/Build Signals
Available in C++20 and later. Tests should cover common/non-common bases, cache non-propagation, double reverse unwrapping, reversed subrange unwrapping, size forwarding, const overloads, and borrowed-range propagation.
