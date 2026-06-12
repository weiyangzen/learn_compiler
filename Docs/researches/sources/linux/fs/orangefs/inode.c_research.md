# Research: sources/linux/fs/orangefs/inode.c

## Purpose
This file implements OrangeFS inode and address-space behavior. It handles page-cache read/writeback, readahead, direct I/O, mmap write faults, attribute changes, permission/getattr hooks, file attributes, inode operation selection, inode lookup by OrangeFS handle, and new inode creation with ACL setup.

## Important APIs and Data Structures
Important exported functions include `orangefs_page_mkwrite()`, `__orangefs_setattr()`, `__orangefs_setattr_mode()`, `orangefs_setattr()`, `orangefs_getattr()`, `orangefs_permission()`, `orangefs_update_time()`, `orangefs_iget()`, and `orangefs_new_inode()`. Key internal structures include `struct orangefs_writepages`, `struct orangefs_write_range`, and OrangeFS private inode data `struct orangefs_inode_s`. Operation tables include `orangefs_address_operations` and `orangefs_file_inode_operations`.

## Control Flow
Read paths call `wait_for_direct_io()` from readahead or `read_folio()`, then mark folios uptodate. Write paths attach private write ranges with current fsuid/fsgid in `write_begin()` or `page_mkwrite()`, mark folios dirty, and later batch contiguous same-credential folios in `writepages()` before sending writes through `wait_for_direct_io()`. Invalidation adjusts or frees private write ranges and may launder dirty data. Direct I/O loops in buffer-sized chunks and updates file size/time for successful writes. Attribute size changes refresh current size, truncate page cache, update i_size, and send `ORANGEFS_VFS_OP_TRUNCATE`; other setattr changes are cached in the inode and pushed through metadata writeback. Inode lookup uses `iget5_locked()` with handle/fsid matching, fetches attributes for new inodes, initializes file/dir/symlink operations, and unlocks the inode. New inode creation applies inherited ACLs and inserts the inode into the hash.

## Dependencies
The file depends on OrangeFS operation service, buffer-map sizing, xattr/ACL helpers, VFS inode/address-space APIs, folio and writeback APIs, mmap fault handling, `fileattr` helpers, block-device types, and utility functions such as `orangefs_inode_getattr()`, `orangefs_inode_setattr()`, and `orangefs_inode_getxattr()`.

## Integration Points
Regular-file operations in `file.c` and directory operations in `dir.c` are attached here. Name operations in `namei.c` call `orangefs_new_inode()` and `orangefs_iget()`. ACL operations in `acl.c` call setattr helpers. The page-cache paths integrate with shared-memory I/O and the userspace daemon through `wait_for_direct_io()`.

## Risks
Private folio write ranges are complex: invalidation, laundering, mmap writes, credential changes, and batched writeback must keep ranges and credentials consistent. Timeout-based mapping revalidation can discard cache under active readers. `__orangefs_setattr()` rejects unsupported sticky/setuid cases and caches metadata updates by credential, requiring writeback ordering. Handle hashing can collide, so `iget5_locked()` matching must remain correct.

## Test and Build Signals
Build requires folio writeback, ACL, fileattr, mmap, and OrangeFS helper definitions. Runtime tests should cover buffered writes across folios, mmap writes, invalidate/truncate races, direct I/O, readahead, setattr/chmod/chown/truncate, getattr/permission refresh, ACL inheritance on create, and inode aliasing for repeated lookups of the same handle.
