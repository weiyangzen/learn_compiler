# Research: sources/linux/tools/include/linux/rbtree_augmented.h

## Purpose

`rbtree_augmented.h` extends the tools rbtree API for trees that maintain derived metadata over each subtree, such as maximum interval end values. It mirrors kernel internals closely enough for tools code copied from augmented rbtree users.

## Important APIs/Data Structures

`struct rb_augment_callbacks` carries `propagate`, `copy`, and `rotate` callbacks. Public helpers are `rb_insert_augmented()`, `rb_insert_augmented_cached()`, `rb_erase_augmented()`, and `rb_erase_augmented_cached()`. Macro templates `RB_DECLARE_CALLBACKS()` and `RB_DECLARE_CALLBACKS_MAX()` generate callback sets. Internal helpers define color constants, parent/color accessors, `rb_set_parent()`, `rb_set_parent_color()`, `__rb_change_child()`, and `__rb_erase_augmented()`.

## Control Flow

Insertion follows normal rbtree linking, but callers update augmented values along the insertion path before invoking `rb_insert_augmented()`. Erase handles the same three structural cases as a standard rbtree delete, copies augmented data from the removed node to the successor, propagates changed values upward, and triggers color rebalance if required.

## Dependencies

The header includes `<linux/compiler.h>` and `<linux/rbtree.h>`. It depends on external `__rb_insert_augmented()` and `__rb_erase_color()` implementations plus caller-provided augmentation callbacks.

## Integration Points

This file integrates interval-like or range-indexed structures with the tools rbtree implementation. It is intended for code that needs efficient subtree summaries while preserving Linux kernel API names and callback semantics.

## Risks

Augmentation correctness is entirely callback-dependent. A wrong `copy`, `rotate`, or `propagate` function can leave tree ordering intact but corrupt range queries. The file also exposes internal helpers, but comments warn that only callbacks and insert/erase prototypes are intended as stable public API.

## Test/Build Signals

Signals include compilation of augmented tree users, insertion and deletion tests that validate both in-order traversal and augmented values after rotations, plus cached-leftmost tests for erase and insert paths.
