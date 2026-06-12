# Research: sources/llvm-project/libcxx/include/__ranges/zip_transform_view.h

## Purpose
Implements C++23 `std::ranges::zip_transform_view` and `views::zip_transform`, applying a callable to corresponding elements from multiple ranges.

## Important APIs/Data Structures
`zip_transform_view<_Fn, _Views...>` stores a `zip_view<_Views...>` and callable in `__movable_box`. Its iterator wraps the inner zip iterator and parent pointer; its sentinel wraps the inner zip sentinel.

## Control Flow
`begin()` wraps `__zip_.begin()`. `end()` returns an iterator for common inner zip ranges or a sentinel otherwise. Dereference accesses the underlying zip iterator tuple through `__zip_view_iterator_access` and invokes the callable on dereferenced component iterators. Movement and random access delegate to the inner zip iterator.

## Dependencies
Depends on C++23 ranges, `zip_view`, `empty_view`, `__movable_box`, invocability/referenceability traits, tuple `apply`, and iterator/category concepts.

## Integration Points
`views::zip_transform` returns an empty view when called with only a nullary function, and a `zip_transform_view` when ranges are provided. It relies on privileged access to `zip_view` iterator internals.

## Risks
Iterator category must degrade to input when the callable returns by value. The parent pointer means iterator lifetime is tied to the view. The zero-range overload has different semantics from the range overload and needs separate tests.

## Test/Build Signals
Available only in C++23 and later. Tests should cover zero ranges, multiple ranges of different lengths, category propagation, value vs reference returns, common/non-common ends, const invocation, sized forwarding, and random-access operations.
