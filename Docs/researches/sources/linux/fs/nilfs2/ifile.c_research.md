# Research: sources/linux/fs/nilfs2/ifile.c

## Purpose
`ifile.c` implements the NILFS inode metadata file, allocating, freeing, locating, and counting on-disk inode entries.

## Important APIs/data structures
- `struct nilfs_ifile_info` extends metadata-file state with a persistent allocator cache.
- `nilfs_ifile_create_inode()` allocates a new disk inode entry and returns its inode number and containing buffer.
- `nilfs_ifile_delete_inode()` clears inode flags and frees the allocator entry.
- `nilfs_ifile_get_inode_block()` returns the metadata block containing an inode entry.
- `nilfs_ifile_count_free_inodes()` derives maximum and free inode counts.
- `nilfs_ifile_read()` instantiates the ifile for a mounted root/checkpoint.

## Control flow
Creation starts allocation at `NILFS_FIRST_INO`, prepares an allocator entry, gets the entry block with create enabled, commits allocation, marks the block and metadata dirty, and returns the live buffer to the caller. Deletion prepares a free entry, gets the block, zeros `i_flags` in the raw inode, dirties and releases the block, then commits the free. Reading the ifile uses `nilfs_iget_locked()`, initializes metadata-file and palloc blockgroup state, attaches the palloc cache, then reads the checkpoint to populate root counters and the ifile inode.

## Dependencies
The file depends on `mdt.c`, persistent allocation helpers from `alloc`, checkpoint reading from `cpfile.c`, raw inode helpers declared in `ifile.h`, and root counters from NILFS inode state.

## Integration points
`inode.c` uses ifile creation, deletion, and block lookup for VFS inode lifecycle. `cpfile.c` stores/restores the ifile inode inside checkpoint entries. Mount code reaches `nilfs_ifile_read()` when constructing a root.

## Risks
The create path returns a held buffer that callers must release or attach to inode state. Deletion clears only raw inode flags before freeing; broader inode teardown is coordinated by `inode.c`. Invalid inode numbers are converted to `-EINVAL` with an error log.

## Test/build signals
Runtime coverage should include inode create/unlink, mount from checkpoint, invalid inode lookup, ENOSPC from inode allocation, and free-inode stat calculation.
