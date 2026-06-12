# Research: sources/linux/fs/hfsplus/bfind.c

## Purpose
Provides HFS+ B-tree search, record read, cursor movement, and catalog-record validation helpers.

## Important APIs/Data Structures
`hfs_find_init()` allocates paired search/current key buffers and locks the tree. `hfs_find_exit()` releases the node, key buffer, and lock. Search strategies include `hfs_find_rec_by_key()` and `hfs_find_1st_rec_by_cnid()`. `__hfs_brec_find()` searches within a node, `hfs_brec_find()` walks root to leaf, `hfs_brec_read()` reads a record, `hfs_brec_goto()` moves a cursor, and `hfsplus_brec_read_cat()` validates catalog entry sizes.

## Control Flow
Tree search starts at the root, validates expected node height/type at each level, binary-searches the current node, follows child CNIDs from index records, and stops at a leaf with the best matching record. Cursor movement walks previous/next leaf links as needed. Catalog read validates record type and exact length before returning success.

## Dependencies
Uses B-node read/lookup helpers, B-tree comparator callbacks, HFS+ key unions, lock class helper `hfsplus_btree_lock_class()`, and catalog record sizing helpers.

## Integration Points
Every HFS+ catalog, extent, attribute, and B-tree record mutation uses this find context. It enforces tree locking around low-level record operations.

## Risks
The search state stores raw offsets and becomes invalid after unrelated mutation. CNID-only search is specialized by tree type and assumes the first key field orders by CNID. Corrupt key lengths produce `-EINVAL` and must not be ignored by callers.

## Test/Build Signals
No direct unit tests. Runtime signals include successful lookup/readdir/xattr/extent searches and robust `-EIO`/`-EINVAL` behavior on malformed test images.
