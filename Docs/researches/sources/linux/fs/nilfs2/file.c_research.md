# Research: sources/linux/fs/nilfs2/file.c

## Purpose
`file.c` provides regular-file VFS operations for NILFS, including fsync and mmap page-fault write preparation.

## Important APIs/data structures
- `nilfs_sync_file()` implements `.fsync`.
- `nilfs_page_mkwrite()` handles writable mmap faults.
- `nilfs_file_vm_ops` installs generic fault/map_pages plus NILFS page_mkwrite.
- `nilfs_file_operations` provides read/write/ioctl/mmap/open/fsync/splice/lease operations.
- `nilfs_file_inode_operations` provides setattr, permission, fiemap, and fileattr operations.

## Control flow
Fsync checks `nilfs_inode_dirty()` and constructs either a data-sync segment for the requested range or a full segment, then flushes the device. Writable mmap faults reject near-full disks, lock and validate the folio, skip already mapped folios, otherwise begin a NILFS transaction, update file time, call `block_page_mkwrite()` with `nilfs_get_block()` to fill holes, mark file buffers dirty, commit, and wait for writeback to complete before returning.

## Dependencies
This file depends on segment construction and device flush functions, transaction helpers, `nilfs_get_block()`, `nilfs_set_file_dirty()`, inode permission/setattr/fiemap/fileattr helpers, and generic VFS file operations.

## Integration points
`inode.c` installs `nilfs_file_operations` and `nilfs_file_inode_operations` for regular files. `ioctl.c` supplies the ioctl entry points. Segment construction observes dirty state created here.

## Risks
Mmap writes must reserve space and instantiate holes before allowing the write fault. The checksum comment means writeback completion is required even if the block device does not require stable writes. ENOSPC near disk full maps to `VM_FAULT_SIGBUS`.

## Test/build signals
Runtime coverage should include fsync with and without dirty data, datasync range flushing, mmap write faults into holes, near-full filesystem mmap behavior, and ioctl/fileattr paths through regular files.
