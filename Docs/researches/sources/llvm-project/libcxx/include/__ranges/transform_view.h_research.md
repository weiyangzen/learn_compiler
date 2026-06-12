# Research: sources/llvm-project/libcxx/include/__ranges/transform_view.h

## Purpose
Implements `std::ranges::transform_view` and `views::transform`, applying a callable lazily to each element.

## Important APIs/Data Structures
`transform_view<_View, _Fn>` stores `_Fn` in `__movable_box` and the base view. Nested `__iterator` stores a parent pointer and base iterator; nested `__sentinel` stores the base sentinel. Helper traits compute iterator concept and category.

## Control Flow
`begin()` builds an iterator at base begin. `end()` returns either a sentinel or iterator for common bases. Dereference invokes the stored function on `*current`. Iterator movement mirrors the underlying range capabilities, adding bidirectional and random-access operations when available.

## Dependencies
Uses `std::invoke`, regular-invocable/referenceable concepts, range access/concepts, `__movable_box`, `views::all`, `view_interface`, size CPO, and range adaptor closure.

## Integration Points
`views::transform` is pipeable. `ranges::to` uses transform for recursive nested conversion. Iterator category preserves stronger categories only when the callable returns a reference; otherwise it degrades to input category.

## Risks
The iterator stores a parent pointer, so iterators depend on view lifetime. Callable return reference-ness affects category and algorithm dispatch. C++20 requires copy-constructible callables while C++23 supports move-constructible through `__movable_box`.

## Test/Build Signals
Available in C++20 and later. Tests should cover input/forward/bidirectional/random-access bases, common and non-common end, const invocation, callable returning value vs reference, size forwarding, pipeline syntax, and move-only callable standard-mode differences.
