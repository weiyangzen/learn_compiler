# Research: sources/llvm-project/libcxx/include/__iterator/aliasing_iterator.h

## Purpose
Defines `__libcpp_aliasing_iterator`, an internal contiguous iterator wrapper used to iterate over storage as another value type while preserving aliasing assumptions.

## Important APIs/Data Structures
Main type is `__libcpp_aliasing_iterator<Alias, BaseIterator>`, with iterator traits, dereference, pointer access, random-access arithmetic, comparisons, and base recovery.

## Control Flow
The wrapper stores a base iterator and translates dereference/address operations through the alias type. Random-access operators forward arithmetic to the base iterator and return wrapped iterators.

## Dependencies
Uses iterator traits, contiguous iterator detection, pointer/address helpers, comparison utilities, and type traits for conversion and category selection. Observed includes in this header: `__config`, `__cstddef/ptrdiff_t.h`, `__iterator/iterator_traits.h`, `__memory/addressof.h`, `__memory/pointer_traits.h`, `__type_traits/is_trivially_constructible.h`, `__type_traits/is_trivially_copyable.h`.

## Integration Points
Useful in libc++ containers or algorithms that need a typed view over contiguous storage without changing ownership or allocation.

## Risks
Strict-aliasing and pointer provenance are the central risks; incorrect alias type or base iterator assumptions can miscompile memory access. Category reporting must match the wrapped iterator capabilities.

## Test/Build Signals
Build with contiguous and random-access bases, verify dereference/address/base round trips, arithmetic/comparison behavior, const conversion, and sanitizer/optimization-sensitive aliasing cases.
