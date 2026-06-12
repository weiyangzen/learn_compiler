# Research: sources/linux/fs/nilfs2/btnode.c

## Purpose
`btnode.c` implements the page-cache backed cache for NILFS B-tree node blocks. It creates, reads, invalidates, and relocates node buffers whose cache key may be a virtual block number or physical block number, depending on the caller and mapping mode.

## Important APIs/data structures
- `nilfs_init_btnc_inode()` initializes the associated B-tree node-cache inode with `nilfs_buffer_cache_aops` and `GFP_NOFS`.
- `nilfs_btnode_create_block()` creates a zeroed node buffer at a cache key and marks it mapped and uptodate.
- `nilfs_btnode_submit_block()` submits synchronous or readahead reads through `submit_bh()`.
- `nilfs_btnode_delete()` forgets a node buffer and invalidates the folio if possible.
- `nilfs_btnode_prepare_change_key()`, `nilfs_btnode_commit_change_key()`, and `nilfs_btnode_abort_change_key()` implement two-phase relocation of a cached node when its search key changes.
- `struct nilfs_btnode_chkey_ctxt` carries old/new keys plus old/new buffer heads.

## Control flow
Cache initialization is simple VFS inode setup. Reads first call `nilfs_grab_buffer()` by logical cache key; if the buffer is already uptodate or dirty, it is returned as a cache hit. Otherwise the function translates virtual block numbers through `nilfs_dat_translate()` unless the cache belongs to the DAT inode, maps the buffer to the physical block for I/O, submits it, then restores `b_blocknr` to the cache key. Key relocation prefers an xarray folio move when block size equals page size; otherwise it falls back to allocating a destination buffer and copying contents at commit.

## Dependencies
This file depends on buffer-head and folio primitives, `nilfs_grab_buffer()`, `nilfs_forget_buffer()`, `nilfs_copy_buffer()`, DAT translation from `dat.c`, metadata/address-space helpers from `mdt.c`, and NILFS buffer flags from `page.h`/`nilfs.h`.

## Integration points
B-tree operations in `btree.c` call these routines for non-root node reads, node allocation, deletion, and key changes during propagation or assignment. GC node reads in `gcinode.c` also use `nilfs_btnode_submit_block()`. Inode attachment in `inode.c` creates the associated node-cache inode that owns this mapping.

## Risks
The key-change path relies on careful folio locking and xarray manipulation; missing an abort or commit cleanup can leave duplicate cache indices. `nilfs_btnode_create_block()` treats preexisting mapped, uptodate, or dirty destination buffers as corruption. The implementation explicitly does not support folio sizes larger than page size in the key-change optimization.

## Test/build signals
Build coverage should compile the NILFS2 module with buffer-head and folio APIs. Runtime signals include successful B-tree insertion/deletion, GC reads of node blocks, and mount/recovery tests that force virtual-to-physical translation and key relocation paths.
