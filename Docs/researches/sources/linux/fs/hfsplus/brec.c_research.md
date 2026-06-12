# Research: sources/linux/fs/hfsplus/brec.c

## Purpose
Mutates individual HFS+ B-tree records, including insertion, removal, node splitting, parent separator updates, and root height growth.

## Important APIs/Data Structures
Exports `hfs_brec_lenoff()`, `hfs_brec_keylen()`, `hfs_brec_insert()`, and `hfs_brec_remove()`. File-local helpers are `hfs_bnode_split()`, `hfs_brec_update_parent()`, and `hfs_btree_inc_height()`. Uses `struct hfs_find_data`, `struct hfs_bnode`, `struct hfs_btree`, `hfsplus_btree_key`, and big-key HFS+ node formats.

## Control Flow
Insert computes big-endian key length, splits a full node, shifts record offsets/data, writes key and entry, updates parent keys for first-record changes, and inserts index records for split nodes. Remove decrements leaf count, unlinks empty nodes, recursively removes parent records, compacts payload bytes, and updates parent keys when record zero changes.

## Dependencies
Depends on HFS+ B-node operations, B-find search strategies, B-tree bitmap allocation, raw HFS+ constants, and tree lock ownership from `hfs_find_init()`.

## Integration Points
Used by HFS+ catalog, extent, and attribute trees for all record-level mutations. `btree.c` writes updated tree headers after allocation count changes.

## Risks
The code is structurally similar to HFS but HFS+ always uses big keys and treats the attributes tree as variable-index-key even without the standard flag. Parent update and split paths are sensitive to stale `fd` offsets. A second split during insertion panics.

## Test/Build Signals
Signals include successful HFS+ file create/delete/rename, xattr create/delete, extent overflow insertion/removal, and malformed B-tree images returning errors instead of corrupting memory.
