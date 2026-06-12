# Research: sources/llvm-project/libcxx/include/__algorithm/sift_down.h

## Purpose
Implements the heap `sift_down` primitive used by heap algorithms to restore the heap property below a root position.

## Important APIs/Data Structures
Defines `__sift_down` variants that accept an algorithm policy, comparator, random-access iterator, heap length, and start position. Important data structures are random-access indices, value temporaries, and comparator references.

## Control Flow
Given a start node, it computes the larger child under the comparator, compares the root with that child, and if necessary moves the root value down along the larger-child path until the heap property is restored. The saved value is finally placed in its destination.

## Dependencies
Depends on iterator operations, iterator traits, move utilities, and comparator reference machinery.

## Integration Points
Used by `make_heap`, `pop_heap`, `sort_heap`, and related heap internals. It assumes random-access iterators and shares comparator semantics with the rest of the heap algorithm family.

## Risks
Index arithmetic is sensitive for odd heap sizes and leaf nodes. Comparator inversions can silently produce invalid heaps. Moving temporaries must support proxy or move-only iterator values correctly.

## Test/Build Signals
Tests should cover heaps of length 0-3, odd/even lengths, custom comparators, move-only values, debug strict-weak-order cases, and integration through `make_heap`/`pop_heap`/`sort_heap`.
