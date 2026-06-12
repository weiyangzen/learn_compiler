# Research: sources/linux/lib/rbtree.c

## Purpose
This file implements the Linux generic red-black tree balancing, erase, replacement, and traversal primitives. It provides non-augmented wrappers plus hooks used by augmented tree APIs.

## Important APIs/Data Structures
Exported functions include `rb_insert_color()`, `rb_erase()`, `rb_erase_linked()`, `__rb_insert_augmented()`, `__rb_erase_color()`, `rb_next()`, `rb_prev()`, `rb_replace_node()`, `rb_replace_node_rcu()`, `rb_next_postorder()`, and `rb_first_postorder()`. Core structures are `struct rb_node`, `struct rb_root`, `struct rb_node_linked`, `struct rb_root_linked`, and `struct rb_augment_callbacks`.

## Control Flow
Insertion uses `__rb_insert()` to repair red-black properties through the standard uncle-red color flip, inner-child rotation, and outer-child rotation cases. Deletion uses `____rb_erase_color()` to rebalance black-height loss through sibling red, sibling black children, near-child red, and far-child red cases. Public non-augmented functions use dummy callbacks so the compiler can optimize augmentation hooks away. Traversal functions compute inorder successor/predecessor or postorder next node by walking child and parent pointers.

## Dependencies
The file depends on `<linux/rbtree_augmented.h>` for low-level helpers and callback contracts, and `<linux/export.h>` for symbol exports. Locking is caller-owned; this file does not embed tree-level synchronization.

## Integration Points
Kernel subsystems embed `struct rb_node` in their own objects and use header helpers to link nodes before calling these balancing routines. `rb_replace_node_rcu()` integrates with RCU readers by publishing the parent pointer change last through the RCU-aware child-change helper.

## Risks
The lockless lookup comments define a narrow safety contract: child-pointer stores use `WRITE_ONCE()` to avoid transient loops, but lockless traversal may miss subtrees during rotation. Callers must maintain ordering, uniqueness policy, and synchronization outside this file. Augmented users must provide correct rotate/copy/propagate callbacks or cached aggregate values become stale.

## Test/Build Signals
`sources/linux/lib/rbtree_test.c` is the local module test for basic, cached, augmented, and traversal behavior. Exported symbols also provide broad build coverage from many kernel users.

