# Research: sources/linux/fs/hfs/brec.c

## Purpose
Implements mutation of individual HFS B-tree records. It inserts and removes keyed records, splits full nodes, propagates separator-key changes to parents, and grows tree height when the root must be replaced.

## Important APIs/Data Structures
`hfs_brec_lenoff()` reads the record offset table and returns a record payload length. `hfs_brec_keylen()` derives catalog/extent key size with fixed and variable index-key handling. `hfs_brec_insert()` and `hfs_brec_remove()` are the public mutation entry points. File-local helpers are `hfs_bnode_split()`, `hfs_brec_update_parent()`, and `hfs_btree_inc_height()`. The code operates on `struct hfs_find_data`, `struct hfs_btree`, `struct hfs_bnode`, `struct hfs_bnode_desc`, and big-endian on-disk key/record formats.

## Control Flow
Insertion ensures a target leaf exists, calculates key plus entry size, splits if there is not enough node space, shifts record offsets and payload bytes, writes the key and entry, then updates parent separator records when inserting at record zero. If a split occurred, it inserts a new index record for the newly allocated node and may grow the root. Removal compacts record data, unlinks empty nodes, recursively removes parent index records, and refreshes parent keys when the first record changes.

## Dependencies
Depends on B-node primitives from `btree.h`, search state from `hfs_find_data`, B-tree bitmap allocation from `hfs_bmap_alloc()`, node lookup/reference management, and HFS on-disk constants from `hfs_common.h` via `hfs_fs.h`.

## Integration Points
Called by HFS catalog, extent, and find code whenever records are created, deleted, or rewritten. Dirty tree metadata is persisted later through `hfs_btree_write()` and inode writeback.

## Risks
Space accounting is delicate because offsets grow from the end while record data grows from the node descriptor. Bad key lengths, corrupt record offsets, or unexpected parent relationships can corrupt the tree. One path still panics on a second split attempt during a single insert, making malformed or extreme layouts high risk.

## Test/Build Signals
No local unit tests. Coverage comes from mounting HFS images and exercising create, rename, delete, truncate, and extent-overflow behavior. Build requires the HFS filesystem objects that provide B-node and B-find primitives.
