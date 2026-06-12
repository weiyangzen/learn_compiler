# Research: sources/linux/include/linux/rbtree_types.h

## Purpose
This header defines the raw data structures and initializer macros for Linux intrusive red-black trees.

## Important APIs/data structures
`struct rb_node` stores packed parent/color state plus right and left child pointers, aligned to `sizeof(long)`. `struct rb_node_linked` extends an rb node with prev/next links. `struct rb_root` stores the root node pointer. `struct rb_root_cached` adds a cached leftmost node. `struct rb_root_linked` combines a root with a linked leftmost node. Initializers are `RB_ROOT`, `RB_ROOT_CACHED`, and `RB_ROOT_LINKED`.

## Control flow
There are no functions. Other rbtree headers and users allocate these structures, embed nodes in containing objects, initialize roots, and use rbtree algorithms to link, rotate, erase, and traverse.

## Dependencies
The file is standalone aside from compiler support for attributes and basic C types. Higher-level headers provide operations and container conversion.

## Integration points
`rbtree.h`, `rbtree_augmented.h`, and `rbtree_latch.h` all depend on these definitions. Any subsystem embedding `struct rb_node` directly relies on this layout.

## Risks
The parent/color packing assumes low pointer bits are available due to alignment. Changing alignment or field order would break all rbtree users and low-level color helpers. Cached and linked roots must be used only with matching helper families.

## Test/build signals
Signals include successful compilation of all rbtree users, structure layout assumptions in low-level tree tests, cached-leftmost tests, linked-node erase tests, and architecture builds sensitive to alignment.
