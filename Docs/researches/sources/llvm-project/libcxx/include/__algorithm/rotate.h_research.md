# Research: sources/llvm-project/libcxx/include/__algorithm/rotate.h

## Purpose
Implements `std::rotate` and the internal `std::__rotate` entry point for forward, bidirectional, random-access, sentinel, and bit-vector iterator cases. It reorders `[first,last)` so `middle` becomes the first element and returns the new position of the original first element plus the resolved last iterator for internal callers.

## Important APIs/Data Structures
`__rotate_left`, `__rotate_right`, `__rotate_forward`, `__rotate_random_access`, category-dispatched `__rotate_impl`, sentinel-aware `__rotate`, the `__bit_iterator` specialization, and public `rotate`. Key data structures are iterator category tags, `_IterOps<_AlgPolicy>`, `pair<Iterator,Iterator>`, and `__bit_array` scratch storage for packed bits.

## Control Flow
The public wrapper delegates to `__rotate<_ClassicAlgPolicy>`. `__rotate` normalizes a sentinel to an iterator, handles empty-side fast paths, then dispatches by iterator category. Forward iterators use cycle-like swapping; bidirectional/random access iterators get single-left/single-right trivial move fast paths; random access trivially assignable values use block `swap_ranges`. The bit specialization rotates packed bits using small temporary bit arrays when one side fits and repeated swaps otherwise.

## Dependencies
Depends on copy/move primitives, backward copy/move, `swap_ranges`, `min`, iterator operations, bit iterators, trivial assignment traits, `move`, and `pair`.

## Integration Points
Used by `<algorithm>` and by range-style internal algorithms that need the pair return from `__rotate`. It shares `_AlgPolicy` iterator customization with libc++ classic and ranges algorithms and has a specialized path for `vector<bool>`-style iterators.

## Risks
Correctness depends on preserving return semantics across category paths and on not applying trivial move shortcuts to proxy or non-trivial values. The random-access path assumes valid distance arithmetic, and bit-iterator rotation is sensitive to off-by-one errors and temporary capacity choices.

## Test/Build Signals
Compile tests should cover constexpr rotation, forward-only/bidirectional/random-access iterators, empty and single-sided rotations, move-only values, proxy bit iterators, and returned iterator positions. libc++ algorithm tests plus vector<bool> rotation tests are the relevant signals.
