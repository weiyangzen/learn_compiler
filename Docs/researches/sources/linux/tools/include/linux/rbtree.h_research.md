# Research: sources/linux/tools/include/linux/rbtree.h

## Purpose

`rbtree.h` exposes the Linux intrusive red-black tree interface for tools code. It provides node/root data structures, link helpers, cached-leftmost variants, replacement/erase prototypes, and generic search helpers while leaving object comparison policy to callers.

## Important APIs/Data Structures

Core structures are `struct rb_node`, which packs parent and color in `__rb_parent_color` plus left/right child pointers, `struct rb_root`, and `struct rb_root_cached` with an `rb_leftmost` cache. Important macros include `RB_ROOT`, `rb_entry()`, `RB_EMPTY_ROOT()`, `RB_EMPTY_NODE()`, `RB_CLEAR_NODE()`, `rb_entry_safe()`, and `rb_for_each()`. Important functions/prototypes include `rb_link_node()`, `rb_insert_color()`, `rb_erase()`, `rb_next()`, `rb_prev()`, `rb_first()`, `rb_last()`, `rb_replace_node()`, `rb_insert_color_cached()`, `rb_erase_cached()`, `rb_find_add()`, `rb_find()`, and `rb_find_first()`.

## Control Flow

Callers search down from `root->rb_node`, choose left or right by a comparator, link a new intrusive `rb_node` with `rb_link_node()`, and rebalance through `rb_insert_color()`. Search helpers implement this comparator-driven descent inline. Cached operations update `rb_leftmost` before delegating to normal tree operations.

## Dependencies

The header includes `<linux/kernel.h>` and `<linux/stddef.h>` for `container_of`, `READ_ONCE`, and base definitions. Balancing and traversal implementations are external to this header and must be linked from the tools rbtree implementation.

## Integration Points

The API integrates many Linux-derived tools data structures that need ordered maps without allocating wrapper nodes. Consumers embed `struct rb_node` in their own records and define comparators over those records.

## Risks

Intrusive trees rely on caller discipline: nodes must not be inserted twice, comparators must impose a stable ordering, and erased nodes should be cleared if later emptiness checks matter. The packed parent/color field assumes pointer alignment leaves low bits free.

## Test/Build Signals

Signals include successful linking with the rbtree implementation and tests covering insertion, lookup, duplicate handling through `rb_find_add()`, ordered iteration with `rb_next()`, erase, replacement, cached leftmost updates, and postorder cleanup.
