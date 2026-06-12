# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_uiom_interval_tree.h

## Purpose
This header declares the usNIC UIOM interval-tree node layout and the exported operations for interval insertion, removal, difference calculation, and cleanup. It is the public contract used by usNIC memory-management code that needs to reason about pinned virtual-address intervals.

## Important APIs/Data Structures
`struct usnic_uiom_interval_node` embeds `struct rb_node rb`, `struct list_head link`, inclusive `start` and `last` bounds, generic interval-tree augmentation field `__subtree_last`, `ref_cnt`, and `flags`. The header declares generated helpers `usnic_uiom_interval_tree_insert()`, `remove()`, `subtree_search()`, `iter_first()`, and `iter_next()`. Higher-level routines are `usnic_uiom_insert_interval()`, `usnic_uiom_remove_interval()`, `usnic_uiom_get_intervals_diff()`, and `usnic_uiom_put_interval_set()`.

## Control Flow
The header itself has no runtime flow, but it documents the intended lifecycle: callers insert a range into a cached RB root, compute a relative complement against existing nodes, remove ranges while receiving zero-ref nodes in a list, and release generated diff nodes with the cleanup API.

## Dependencies
It includes `linux/rbtree.h` and relies on `linux/interval_tree_generic.h` in the implementation to generate declared symbols. Consumers must provide a `struct rb_root_cached` and `struct list_head` storage.

## Integration Points
This is included by `usnic_uiom_interval_tree.c` and by usNIC UIOM users that maintain memory registration intervals. The inclusive range convention and `flags`/`flag_mask` semantics are shared with callers.

## Risks
The header exposes the node internals, so callers can corrupt tree/list state if they mutate `rb`, `link`, `start`, `last`, or `__subtree_last` directly. The comments place freeing responsibility on callers for removed nodes, making ownership discipline important.

## Test/Build Signals
Compile-time validation occurs when the implementation expands the interval-tree macro against this struct. API-level tests should ensure callers initialize roots/lists correctly and follow ownership rules for `removed` and `diff_set` lists.
