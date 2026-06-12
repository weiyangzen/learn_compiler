# Research: sources/linux/tools/include/linux/interval_tree_generic.h

## Purpose
Provides the macro template for generating augmented red-black interval tree implementations.

## Important APIs/data structures
`INTERVAL_TREE_DEFINE(ITSTRUCT, ITRB, ITTYPE, ITSUBTREE, ITSTART, ITLAST, ITSTATIC, ITPREFIX)` which generates insert, remove, subtree search, first-iterator, and next-iterator functions.

## Control flow
Generated insertion walks the rb-tree by interval start while updating subtree maximum last endpoints, then inserts with augmented callbacks. Search prunes by subtree max and leftmost start checks, returning intervals intersecting `[start,last]`. Next iteration explores right subtrees then walks parents until a later intersecting node is found.

## Dependencies
Includes `linux/rbtree_augmented.h` and relies on rb-tree cached roots, parent links, and augmentation callbacks.

## Integration points
Used by code that needs custom interval trees without a dedicated typed implementation.

## Risks
The macro assumes caller-provided `ITSTART`/`ITLAST` are consistent and that node lifetime and locking are managed externally. Macro expansion is large and hard to debug.

## Test/build signals
Typed interval tree tests should insert overlapping and non-overlapping ranges, verify iteration order, remove nodes, and validate empty-tree fast paths.
