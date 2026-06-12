# Research: sources/llvm-project/libcxx/include/__iterator/permutable.h

## Purpose
Defines the C++20 `permutable` concept for algorithms that reorder elements in place.

## Important APIs/Data Structures
Concept `permutable<I>` requires a forward iterator that is indirectly movable/storable and indirectly swappable with itself.

## Control Flow
No runtime flow; it composes movement and swap constraints needed by permutation/sorting algorithms.

## Dependencies
Uses iterator concepts, indirectly_movable, and iter_swap support. Observed includes in this header: `__config`, `__iterator/concepts.h`, `__iterator/iter_swap.h`. Feature/availability gates observed: C++20.

## Integration Points
Used by ranges algorithms such as sort, stable_sort-like operations, partition, and permutation utilities.

## Risks
Proxy iterators rely on the indirect movement and swapping constraints being exactly right. Under-constraining yields poor diagnostics inside algorithms.

## Test/Build Signals
Compile algorithms with ordinary mutable iterators, proxy iterators, const iterators, move-only values, and non-swappable references.
