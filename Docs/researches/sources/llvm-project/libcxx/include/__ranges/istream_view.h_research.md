# Research: sources/llvm-project/libcxx/include/__ranges/istream_view.h

## Purpose
Implements `std::ranges::basic_istream_view`, `istream_view`, `wistream_view`, and `views::istream`, exposing stream extraction as an input range.

## Important APIs/Data Structures
`basic_istream_view<_Val, _CharT, _Traits>` stores a pointer to `basic_istream` and a cached `_Val __value_`. Its move-only iterator stores a parent pointer and models an input iterator; end is `default_sentinel_t`.

## Control Flow
`begin` performs the first extraction into `__value_` and returns an iterator. Increment extracts the next value. Dereference returns a reference to the cached value, and comparison with default sentinel checks stream state.

## Dependencies
Uses stream forward declarations, movable/default-initializable concepts, default sentinel, pointer addressof, view interface, derived-from checks for the CPO, and string forwards.

## Integration Points
Exposed as `ranges::istream_view<T>` and `views::istream<T>(stream)`. It integrates stream extraction with ranges pipelines as a single-pass input range.

## Risks
The view borrows the stream by pointer and does not own it; stream lifetime must exceed the view and iterator. Calling `begin` starts extraction, so repeated begin calls consume input. Iterator copies are deleted to enforce input semantics.

## Test/Build Signals
Tests should cover reading values until stream failure, begin side effects, move-only iterator behavior, char and wide-char aliases where enabled, custom extractable types, and rejection of non-default-initializable or non-extractable values.
