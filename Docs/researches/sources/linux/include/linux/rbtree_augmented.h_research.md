# Research: sources/linux/include/linux/rbtree_augmented.h

## Purpose
This header provides augmented red-black tree support, allowing subtree metadata to be maintained during insertions, deletions, and rotations.

## Important APIs/data structures
`struct rb_augment_callbacks` contains `propagate`, `copy`, and `rotate` callbacks. Public helpers include `rb_insert_augmented()`, `rb_insert_augmented_cached()`, `rb_add_augmented_cached()`, `rb_erase_augmented()`, and `rb_erase_augmented_cached()`. `RB_DECLARE_CALLBACKS()` and `RB_DECLARE_CALLBACKS_MAX()` generate common callback sets. Internal helpers define rb color/parent manipulation, child replacement, RCU child replacement, and augmented erase logic.

## Control flow
On insertion, users update augmented data along the search path, link the node, and call augmented insertion so rotations can update metadata. On deletion, erase logic copies augmented values to successors, propagates changes upward, and rebalances with rotation callbacks.

## Dependencies
It includes compiler definitions, `rbtree.h`, and RCU update helpers. It depends on normal rbtree node layout and parent/color packing.

## Integration points
Interval trees and other range-indexed structures use this header to cache subtree maxima or similar values. Cached-root variants integrate with APIs that need O(1) leftmost lookup.

## Risks
The header notes that only callbacks and public insert/erase prototypes are intended as stable API; internal helpers should not be depended on. Incorrect callback logic silently corrupts augmented metadata even if tree ordering remains valid.

## Test/build signals
Signals include interval-tree style tests, insertion/deletion with rotations, cached-leftmost augmented trees, duplicate and boundary intervals, and validation that augmented values match a full subtree recomputation after mutations.
