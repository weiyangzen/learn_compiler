# Research: sources/linux/fs/nilfs2/inode.c

## Purpose
`inode.c` implements NILFS VFS inode lifecycle, file block mapping, address-space operations, dirty tracking, truncation, inode serialization, special inode setup, and fiemap.

## Important APIs/data structures
- `struct nilfs_iget_args` keys inode-cache lookups by inode number, checkpoint/root, and NILFS inode type.
- `nilfs_get_block()` maps or allocates file blocks through the inode bmap.
- `nilfs_aops` and `nilfs_buffer_cache_aops` define file and buffer-cache address-space behavior.
- `nilfs_new_inode()`, `nilfs_iget()`, `nilfs_iget_for_gc()`, and `nilfs_iget_for_shadow()` create or retrieve normal, GC, and shadow inodes.
- `nilfs_attach_btree_node_cache()` and detach manage associated btnode-cache inodes.
- `nilfs_write_inode_common()`, `nilfs_read_inode_common()`, `nilfs_update_inode()`, `__nilfs_mark_inode_dirty()`, and `nilfs_dirty_inode()` serialize inode metadata.
- `nilfs_truncate()`, `nilfs_evict_inode()`, `nilfs_setattr()`, `nilfs_permission()`, and `nilfs_fiemap()` implement VFS behavior.

## Control flow
Block lookup takes the DAT metadata read semaphore, uses `nilfs_bmap_lookup_contig()`, and maps contiguous physical blocks; if missing and `create` is set, it starts a transaction and inserts a delayed block into the bmap. Reads and readahead are mpage-based, while write_begin/write_end bracket block writes in NILFS transactions and update dirty block counts. Inode reads fetch the raw inode from ifile, load common fields, read bmap data for regular/dir/symlink files, and install type-specific operation tables. Eviction truncates mappings, updates ifile and counters for deleted normal inodes, and avoids writes when read-only or writer-detached. Fiemap merges committed extents with delayed-allocation extents.

## Dependencies
This file depends on bmap, DAT, cpfile/ifile, btnode, segment construction, NILFS page dirty helpers, VFS inode/address-space APIs, ACL/security helpers declared elsewhere, and Linux fiemap/direct-I/O primitives.

## Integration points
All regular file, directory, symlink, metadata, GC, and shadow inode flows converge here. `file.c` and `dir.c` operation tables are installed from this file. `btree.c`, `direct.c`, and `mdt.c` rely on inode block counters and node-cache attachment.

## Risks
Dirty inode state spans buffer heads, ifile metadata, `ns_dirty_files`, and segment-constructor state. The checked source text includes duplicated `ii->i_type = NILFS_I_TYPE_NORMAL;` and duplicated `return ERR_PTR(err);` in shadow inode setup, which are review/build signals. `nilfs_iget_for_shadow()` appears to return the input inode when an existing shadow inode is found; that behavior should be verified against intended cache semantics.

## Test/build signals
Runtime coverage should include file read/write/mmap, sparse allocation, direct I/O reads, truncation, unlink/evict, snapshot write permission denial, fiemap with delayed allocation, GC inode creation, and metadata corruption in raw inode fields.
