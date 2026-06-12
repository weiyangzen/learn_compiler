# Research: sources/linux/security/selinux/ss/hashtab.c

## Purpose

This file implements the generic chained hash table used by SELinux policy symbol tables and related mappings.

## Important APIs/Data Structures

- Slab cache `hashtab_node_cachep` allocates `struct hashtab_node`.
- `hashtab_init()` allocates the bucket array sized to the next power of two from an element hint.
- `__hashtab_insert()` inserts an already-positioned node.
- `hashtab_destroy()`, `hashtab_map()`, `hashtab_duplicate()`, and debug-only `hashtab_stat()` manage traversal, destruction, copying, and diagnostics.
- `hashtab_cache_init()` creates the node slab.

## Control Flow

The inline wrapper in `hashtab.h` computes bucket and sorted insertion point, then calls `__hashtab_insert()`. Destruction frees only hash table nodes and bucket arrays; caller-owned keys/datums must be freed separately or through `hashtab_map()`. Duplication allocates a new table, invokes a caller-provided copy callback for each node, preserves chain order with a tail pointer, and unwinds with a caller-provided destroy callback on error.

## Dependencies

The file depends on kernel allocation/slab APIs, errno, SELinux allocation helper macros from `security.h`, and public structures from `hashtab.h`.

## Integration Points

Policy symbol tables use this implementation for users, roles, types, classes, booleans, and other policy-indexed data. Conditional policy duplication uses `hashtab_duplicate()` for boolean tables.

## Risks

`hashtab_destroy()` does not free keys/datums, so callers must pair it with proper per-entry cleanup. `hashtab_duplicate()` returns `-ENOMEM` for copy callback failures as well as allocation failures, losing specific error detail. The table size is zero when the hint is zero, and insert/search wrappers treat zero-sized tables specially.

## Test/Build Signals

Tests should cover duplicate key rejection through the inline insert path, sorted chain lookup, zero-sized table behavior, duplicate cleanup on mid-copy failure, and debug hash statistics when enabled.
