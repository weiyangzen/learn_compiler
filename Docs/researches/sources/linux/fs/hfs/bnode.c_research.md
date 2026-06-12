# Research: sources/linux/fs/hfs/bnode.c

## Purpose
`bnode.c` implements low-level HFS B-tree node cache, page-backed node reads/writes, validation, node linking/unlinking, hash lookup, creation, reference counting, and deletion cleanup.

## Important APIs/data structures
Public APIs include `hfs_bnode_read`, `hfs_bnode_read_u16`, `hfs_bnode_read_u8`, `hfs_bnode_read_key`, `hfs_bnode_write`, `hfs_bnode_write_u16`, `hfs_bnode_write_u8`, `hfs_bnode_clear`, `hfs_bnode_copy`, `hfs_bnode_move`, `hfs_bnode_dump`, `hfs_bnode_unlink`, `hfs_bnode_findhash`, `hfs_bnode_unhash`, `hfs_bnode_find`, `hfs_bnode_free`, `hfs_bnode_create`, `hfs_bnode_get`, and `hfs_bnode_put`. It manipulates `struct hfs_bnode`, `struct hfs_btree`, node hash buckets, flags such as `HFS_BNODE_NEW`, `HFS_BNODE_ERROR`, and `HFS_BNODE_DELETED`, and page arrays.

## Control flow
Read/write helpers validate offsets and clamp lengths to node size before copying to or from mapped pages and marking dirty pages. `hfs_bnode_find` first checks the tree hash under `hash_lock`; if absent, `__hfs_bnode_create` allocates a node, inserts it into the hash, reads backing pages, and marks it new. The finder then reads the node descriptor, validates node type/height and record offset table ordering, clears the NEW flag, wakes waiters, and returns the node. Creation zeroes node pages for newly allocated bnodes. Put decrements the refcount under the hash lock and, for deleted nodes, unhashes, clears disk content, frees the allocation map entry, and releases pages.

## Dependencies
The file depends on `btree.h`, Linux page cache APIs, page copy/zero helpers, local page mapping, allocation, spinlocks, wait queues, endian conversion, and HFS btree map freeing.

## Integration points
All HFS B-tree search and mutation code relies on these node primitives. `bfind.c` uses read and find APIs; record insertion/removal code uses move/copy/clear/write APIs; node deletion integrates with btree bitmap freeing.

## Risks
Several write/copy helpers only operate on `node->page[0]`, so multi-page bnodes require careful review; read handles multiple pages. Offset correction logs and truncates overlong requests rather than failing, which may hide corruption. The snapshot contains a duplicated assignment in `hfs_bnode_dump`, a source-quality signal. Hash/refcount interactions rely on waiters observing `HFS_BNODE_NEW` clearing after validation.

## Test/build signals
Build signals include page API compatibility and helper prototypes in `btree.h`. Runtime tests should load valid and corrupt nodes, validate offset-table rejection, create/delete nodes, traverse hash reuse under concurrent lookup, read/write across page boundaries, and ensure dirty pages are written.
