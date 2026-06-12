# Research: sources/llvm-project/libcxx/include/__iterator/istream_iterator.h

## Purpose
Implements formatted-input `std::istream_iterator`.

## Important APIs/Data Structures
Defines `istream_iterator<T, CharT, Traits, Distance>`, constructors from streams/default sentinel, dereference/arrow, pre/post-increment, equality, and C++20 default-sentinel comparisons.

## Control Flow
The iterator stores stream pointer, cached value, and an end flag. Construction and increment call an internal read helper that extracts into the cache and marks end on stream failure.

## Dependencies
Uses `__fwd/istream.h`, iterator base/traits, char traits, addressof, and C++20 concepts/default sentinel when enabled. Observed includes in this header: `__config`, `__cstddef/ptrdiff_t.h`, `__fwd/istream.h`, `__fwd/string.h`, `__iterator/default_sentinel.h`, `__iterator/iterator.h`, `__iterator/iterator_traits.h`, `__memory/addressof.h`. Feature/availability gates observed: C++20.

## Integration Points
Allows algorithms to consume formatted stream input as an input iterator.

## Risks
Single-pass semantics and cached value lifetime are subtle. Equality depends on end state, not stream identity alone; extraction failures must transition to end.

## Test/Build Signals
Read primitive and custom extractable types, compare default/end iterators, post-increment cache behavior, stream failure/eof, C++20 sentinel comparisons, and algorithm use.
