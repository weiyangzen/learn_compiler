# Research: sources/linux/include/linux/btree.h

## Purpose
Declares the generic in-kernel B+tree API for mapping fixed-width integer keys to non-NULL pointers, plus typed wrappers for common key sizes.

## Important APIs/Data Structures
`struct btree_head` stores the root node, mempool, and height. Public operations include `btree_init()`, `btree_destroy()`, lookup, insert, update, remove, merge, last, get previous, and visitor variants. It includes the 128-bit wrapper and instantiates a long-key wrapper through `btree-type.h`.

## Control Flow
The implementation is external. Declared operations manage tree nodes through a mempool, traverse by geometry, and expose reverse traversal via `btree_last()` and `btree_get_prev()`.

## Dependencies
Includes `linux/kernel.h` and `linux/mempool.h`; depends on `linux/btree-128.h` and `linux/btree-type.h` for typed wrappers.

## Integration Points
Serves kernel subsystems that need compact ordered maps without embedding a full custom tree.

## Risks
Insert requires absent keys and non-NULL values. Merge can partially move entries on allocation failure and treats duplicate keys as a bug. Callers must choose the matching geometry for key width.

## Test/Build Signals
Build verifies wrapper generation. Runtime tests should cover empty trees, allocation failure, duplicate-key handling, reverse iteration, merge partial-failure behavior, and mempool lifecycle.
