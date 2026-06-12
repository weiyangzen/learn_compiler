# Research: sources/linux/fs/hfsplus/bnode.c

## Purpose
Implements low-level HFS+ B-tree node I/O, validation, caching, reference management, link updates, and deleted-node reclamation.

## Important APIs/Data Structures
Exports byte access helpers `hfs_bnode_read/write/clear/copy/move`, scalar/key readers, `hfs_bnode_dump()`, `hfs_bnode_unlink()`, hash lookup/create/find/unhash/free, reference get/put, and `hfs_bnode_need_zeroout()`. Uses `struct hfs_bnode`, `struct hfs_btree`, node descriptor records, node flags, page arrays, and the tree node hash table.

## Control Flow
Read/write helpers validate offsets, clamp lengths, map one or more pages, copy/move/zero bytes, and dirty pages on writes. `hfs_bnode_find()` reuses cached nodes or creates one, reads backing pages, validates descriptor type/height and record offset table ordering, then clears the new flag. `hfs_bnode_put()` decrements refcount; deleted nodes are unhashed, optionally zeroed, returned to the B-tree bitmap, and freed.

## Dependencies
Uses page-cache APIs, B-tree bitmap free, offset validation helpers from HFS+ headers, raw node constants, spinlocks, wait queues, and volume attributes for unused-node zeroing policy.

## Integration Points
All HFS+ B-tree search and mutation code uses these primitives. `btree.c` relies on hash lookup and node creation for allocation-map operations.

## Risks
This is a high-risk corruption boundary: offset validation failures silently turn some reads/writes into no-ops after logging. Copy/move across pages is complex. Refcount/hash locking must be correct to avoid freeing nodes still in use.

## Test/Build Signals
No isolated tests. Signals include B-tree operations under create/delete/rename/xattr/extent workloads and malformed-image tests that trigger validation without memory corruption.
