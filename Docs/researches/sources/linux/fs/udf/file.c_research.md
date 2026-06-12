# Research: sources/linux/fs/udf/file.c

## Purpose
`file.c` implements UDF regular-file VFS operations. It handles buffered writes, mmap write faults, ioctls, file release cleanup, fsync, setattr/truncate integration, and operation tables for regular files.

## Important APIs/Data Structures
- File operations: `udf_file_operations` with read/write iterators, mmap, ioctl, release, fsync, splice, llseek, and leases.
- Inode operations: `udf_file_inode_operations` with `udf_setattr`.
- VM operations: `udf_file_vm_ops` and `udf_page_mkwrite`.
- Public helper: `udf_fsync`; ioctl entry: `udf_ioctl`.
- State used: `struct udf_inode_info`, especially `i_alloc_type`, `i_lenAlloc`, `i_lenEAttr`, `i_data`, `i_data_sem`, and metadata buffer tracking.

## Control Flow
`udf_file_write_iter` locks the inode, runs generic write checks, expands an in-ICB file to normal extents when the write no longer fits inside the file entry, delegates to generic file write, updates inline allocation length for in-ICB writes, unlocks, marks the inode dirty, and performs synchronous writeback when required. `udf_page_mkwrite` handles mmap writes by starting a page fault, locking the mapping and folio, validating size, allocating blocks with `__block_write_begin` for non-inline files, committing the write, marking dirty, and waiting for stable page state.

`udf_ioctl` handles volume identifier reads, block relocation for privileged users, and extended-attribute size/block queries. `udf_release_file` discards preallocation and truncates tail extents on last writable close. `udf_setattr` validates ownership/mode changes against mount-enforced uid/gid, calls `udf_setsize` for size changes, updates extra UDF permissions, copies attributes, and marks the inode dirty.

## Dependencies
The file depends on UDF declarations, inode/superblock helpers, VFS generic file APIs, page cache and block write helpers, user-copy helpers, capabilities, `udf_get_block`, `udf_expand_file_adinicb`, `udf_setsize`, `udf_discard_prealloc`, `udf_truncate_tail_extent`, `mmb_fsync`, and block relocation support.

## Integration Points
- `inode.c` assigns `udf_file_operations` and `udf_file_inode_operations` when reading regular-file inodes.
- `dir.c` reuses `udf_ioctl` and `udf_fsync` in directory operations.
- Allocation and extent mutation in `inode.c` are triggered by writes, mmap faults, truncate, and release cleanup.
- Mount flags controlling fixed uid/gid affect `udf_setattr`.

## Risks
- In-ICB to extent conversion must preserve data on writeback failure; file writes and mmap faults depend on this transition.
- `udf_page_mkwrite` must coordinate page fault, invalidate lock, folio lock, and filesystem pagefault accounting to avoid races with truncate.
- Ioctls expose raw extended attribute data and block relocation; permission checks must remain correct.
- Release-time preallocation discard occurs only for the last writable close and requires inode locking to avoid races with size changes.

## Test/Build Signals
- Tests should cover buffered writes, writes that expand in-ICB files, mmap write faults, truncate grow/shrink through setattr, uid/gid override mount options, ioctls including error paths, fsync, and last-close preallocation cleanup.
- Build signals require linkage with `inode.o`, `lowlevel.o`/block relocation support, and metadata buffer helpers.
