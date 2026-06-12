# Research: sources/llvm-project/libcxx/include/__iterator/capacity_aware_iterator.h

## Purpose
Defines a C++26 internal contiguous iterator wrapper that bounds arithmetic by a compile-time maximum range capacity.

## Important APIs/Data Structures
Main type is `__capacity_aware_iterator<Iter, Tag, RangeMaxElements>` plus factory `__make_capacity_aware_iterator`. It exposes contiguous/random-access operations, comparison, arithmetic, and pointer access.

## Control Flow
The wrapper stores only the underlying iterator. Dereference and simple increments forward directly; indexed and offset movement assert that the absolute offset is within the declared maximum element count before applying arithmetic.

## Dependencies
Uses assertions, contiguous iterator concepts, iterator traits, `to_address`, `size_t`, ordering, and move support. Observed includes in this header: `__assert`, `__compare/ordering.h`, `__compare/three_way_comparable.h`, `__config`, `__cstddef/size_t.h`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__iterator/iterator_traits.h`, `__memory/pointer_traits.h`, `__type_traits/is_constructible.h`, `__type_traits/is_convertible.h`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++26.

## Integration Points
Intended for future libc++ container hardening where an iterator cannot know exact bounds but can reject movements beyond the maximum possible container range.

## Risks
Available only in C++26 mode. The range maximum is a coarse bound, so it is not a substitute for exact begin/end checking; wrong template parameters can either over-permit or over-reject movement.

## Test/Build Signals
Compile in C++26, verify contiguous iterator conformance, arithmetic/index assertions around the max bound, interconversion of compatible iterators, and no overhead for ordinary dereference/comparison.
