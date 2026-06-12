# Research: sources/linux/tools/lib/rbtree.c

## Purpose
Implements Linux-style red-black tree insertion, deletion, replacement, and traversal for tools code. It mirrors kernel rbtree behavior, including support for augmented-tree callbacks.

## Important APIs/Data Structures
Public functions include `rb_insert_color()`, `rb_erase()`, `__rb_insert_augmented()`, `__rb_erase_color()`, `rb_first()`, `rb_last()`, `rb_next()`, `rb_prev()`, `rb_replace_node()`, `rb_first_postorder()`, and `rb_next_postorder()`. Data structures come from `linux/rbtree_augmented.h`: `struct rb_node`, `struct rb_root`, and `struct rb_augment_callbacks`.

## Control Flow
Insertion uses `__rb_insert()` to repair red-black invariants with color flips and rotations, invoking an augmentation rotate callback. Deletion uses `__rb_erase_augmented()` from the header, then `____rb_erase_color()` to rebalance double-black cases. Traversal helpers walk left/right/parent links for sorted or postorder iteration.

## Dependencies
Includes `linux/rbtree_augmented.h` and `linux/export.h`. It depends on macros/helpers such as `rb_parent()`, `rb_set_parent_color()`, `__rb_change_child()`, `WRITE_ONCE()`, and `RB_EMPTY_NODE()`.

## Integration Points
Shared by userspace tools that need kernel-compatible intrusive rbtrees. Callers provide search/link logic externally, then call `rb_insert_color()` after linking or `rb_erase()` before removing.

## Risks
Correctness depends on callers linking nodes correctly and preserving parent/color fields. Lockless lookup comments require `WRITE_ONCE()` discipline, but external users must still provide synchronization for mutation. Augmented users must supply correct callbacks.

## Test/Build Signals
Build requires toolchain access to kernel headers under `tools/include`. Tests should insert/delete varied key orders, validate sorted traversal, postorder traversal, replacement, and augmented callback behavior.
