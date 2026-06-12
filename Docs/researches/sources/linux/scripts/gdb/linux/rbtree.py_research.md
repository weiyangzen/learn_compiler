# Research: sources/linux/scripts/gdb/linux/rbtree.py

## Purpose
`rbtree.py` provides generic GDB traversal helpers for Linux red-black trees and registers convenience functions for first, last, next, and previous nodes.

## Important APIs/Data Structures
The file caches `struct rb_root` and `struct rb_node`. Helpers include `rb_inorder_for_each()`, `rb_inorder_for_each_entry()`, `rb_first()`, `rb_last()`, `rb_parent()`, `rb_empty_node()`, `rb_next()`, and `rb_prev()`. GDB functions are `$lx_rb_first`, `$lx_rb_last`, `$lx_rb_next`, and `$lx_rb_prev`.

## Control Flow
Inorder traversal recursively visits left child, current node, and right child. `rb_first()` and `rb_last()` follow leftmost or rightmost chains from the root. `rb_next()` and `rb_prev()` handle child subtrees first, then walk parent pointers encoded in `__rb_parent_color` until they find the successor or predecessor.

## Dependencies
The module depends on GDB Python and `linux.utils.container_of()`. It assumes Linux's `struct rb_node` layout and parent/color packing.

## Integration Points
`proc.py` uses `rb_inorder_for_each_entry()` to walk mount trees, and `timerlist.py` uses `rb_next()` for timer queues. The exported GDB functions are useful for ad hoc tree inspection.

## Risks
Malformed trees or stale pointers can cause recursion errors, invalid memory reads, or incorrect traversal. The file has subtle pointer/value shape differences: `rb_prev()` returns a dereferenced node in one branch but a pointer in others.

## Test/Build Signals
Interactive checks should cover empty roots, single-node trees, multi-node traversal, and embedded-node recovery via `container_of()`. Consumers should verify returned value shape before using it in new helpers.
