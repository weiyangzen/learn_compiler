# Research: sources/gcc/libiberty/splay-tree.c

## Purpose
Implements libiberty's generic splay tree container, providing self-adjusting associative storage for integer-, pointer-, or string-like keys through caller-supplied comparison and allocation hooks.

## Important APIs/Data Structures
Core exported APIs are `splay_tree_new`, `splay_tree_new_with_allocator`, `splay_tree_new_typed_alloc`, `splay_tree_delete`, `splay_tree_insert`, `splay_tree_remove`, `splay_tree_lookup`, `splay_tree_max`, `splay_tree_min`, `splay_tree_predecessor`, `splay_tree_successor`, and `splay_tree_foreach`. Important data structures are `struct splay_tree_s`, `struct splay_tree_node_s`, and the callback types from `splay-tree.h` for comparison, deletion, allocation, and traversal. Internal helpers include `rotate_left`, `rotate_right`, `splay_tree_splay`, and the non-recursive `splay_tree_delete_helper` and `splay_tree_foreach_helper`.

## Control Flow
Most operations begin by splaying the requested key toward the root using zig, zig-zig, and zig-zag rotations. Insertion splays first, then either replaces the root payload for an equal key or allocates a new root and reattaches the old root on one side. Removal splays the target, frees the root when matched, and reconnects the left/right subtrees by attaching the right subtree to the rightmost node of the left subtree. Deletion and in-order traversal intentionally avoid recursion: one repurposes the `key` field as a pending-work chain, and the other uses a dynamically resized explicit stack.

## Dependencies
Includes `config.h`, `libiberty.h`, and `splay-tree.h`, then uses `malloc`/`free` via default allocators, `strcmp` for string comparison, and libiberty vector allocation macros in the traversal helper.

## Integration Points
The module is a reusable container layer for GCC and libiberty clients that need keyed storage without baking in a single key type. It integrates with client-owned payload lifetimes through `delete_key` and `delete_value`, and can be redirected to custom allocators by the `*_with_allocator` and `*_typed_alloc` constructors.

## Risks
Operations mutate tree shape aggressively, so callers cannot rely on stable node positions after lookups. The non-recursive delete helper reuses the `key` field as a linked-list pointer during teardown, which is efficient but subtle. Insert-replace semantics free the previous key and value on duplicates, so callers must not retain ownership assumptions. Traversal allocates temporary storage and can fail only through libiberty's fatal allocation path. Comparator correctness is entirely delegated to the caller.

## Test/Build Signals
There is no dedicated testsuite file in the listed set for splay trees. Build-time evidence comes from the public constructors, the typed allocator documentation block, and the fact that the implementation contains specialized comparison helpers and a traversal API intended for broad reuse.
