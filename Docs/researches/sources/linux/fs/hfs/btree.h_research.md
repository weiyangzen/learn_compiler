# Research: sources/linux/fs/hfs/btree.h

## Purpose
Defines the in-memory HFS B-tree abstraction and exports the internal B-tree, B-node, record, and search APIs shared across HFS catalog and extent code.

## Important APIs/Data Structures
`struct hfs_btree` stores the superblock, backing inode, key comparator, root/leaf/map counts, node size, depth, lock, and node hash table. `struct hfs_bnode` caches a node's links, type, height, record count, flags, wait queue, refcount, page offset, and backing pages. `struct hfs_find_data` holds search keys, current node, record index, and current key/entry offsets and lengths. The header declares `hfs_btree_open/close/write`, bitmap allocation helpers, B-node accessors, record insertion/removal, and search traversal helpers.

## Control Flow
This file has no runtime flow, but it establishes the call contract: users initialize a find context for a tree, use record search/read/goto helpers, mutate records under the tree lock, and release references through `hfs_find_exit()` or `hfs_bnode_put()`.

## Dependencies
Includes `hfs_fs.h`, which pulls VFS, buffer-head, HFS common raw format, and filesystem-private state. The `btree_keycmp` callback depends on the shared `btree_key` union from HFS common definitions.

## Integration Points
Used by HFS B-tree implementation, B-node/B-find files, catalog operations, extent operations, inode writeback, MDB mount, and directory iteration.

## Risks
The structs expose low-level fields directly, so callers must preserve locking, endian conversion, refcounts, and offset invariants. Search data contains raw offset/length state that becomes stale after mutation unless helper flow is followed.

## Test/Build Signals
Header compile success validates type visibility across the HFS object set. Behavioral signals come indirectly from all HFS catalog and extent operations.
