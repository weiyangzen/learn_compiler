# Research: sources/linux/fs/nilfs2/btnode.h

## Purpose
`btnode.h` declares the NILFS B-tree node-cache interface shared by the B-tree, GC, and inode/metadata layers.

## Important APIs/data structures
- `struct nilfs_btnode_chkey_ctxt` stores `oldkey`, `newkey`, original `bh`, and optional destination `newbh` for two-phase key relocation.
- `nilfs_init_btnc_inode()` configures an inode as a B-tree node-cache holder.
- `nilfs_btnode_cache_clear()` invalidates all cached node pages.
- `nilfs_btnode_create_block()` allocates a new cached node block.
- `nilfs_btnode_submit_block()` reads or readaheads a node block.
- `nilfs_btnode_delete()` removes a cached node buffer.
- The prepare/commit/abort key-change trio exposes transactional cache-key movement.

## Control flow
The header exposes a prepare/commit/abort pattern rather than a single relocation call so B-tree and DAT updates can reserve resources first, then either complete or unwind coherently. The read API accepts both a cache key and a physical block number, allowing callers to pass known physical addresses or request DAT translation.

## Dependencies
The interface imports Linux `types`, `buffer_head`, `fs`, and `backing-dev` definitions. It is coupled to NILFS buffer semantics through the implementation, but keeps the header limited to common kernel types plus `struct buffer_head` and `struct address_space`.

## Integration points
`btree.c` uses the API for non-root node cache allocation, lookup, deletion, and block-number/key changes. `gcinode.c` uses node submission for cleaner reads. `inode.c` uses initialization when attaching associated B-tree node-cache inodes.

## Risks
Callers must preserve buffer-head references and call the matching commit or abort after `nilfs_btnode_prepare_change_key()`. The context structure exposes mutable `bh`, so callers must read back the final buffer from the context after commit.

## Test/build signals
Any compile break here affects `btree.c`, `gcinode.c`, `inode.c`, and metadata helpers. Runtime smoke tests should include B-tree file growth, cleaner movement of node blocks, and teardown paths that clear node caches.
