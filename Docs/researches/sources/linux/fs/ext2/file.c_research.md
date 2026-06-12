# Research: sources/linux/fs/ext2/file.c

## Purpose
This file implements ext2 regular-file operations: buffered, direct I/O, optional DAX I/O and faults, fsync, mmap preparation, open/release behavior, and the regular-file inode operation table.

## Important APIs/Data Structures
- `ext2_file_operations` installs llseek, read/write iterators, ioctls, mmap preparation, open/release, fsync, splice, unmapped-area, and lease operations.
- `ext2_file_inode_operations` installs xattr listing, getattr/setattr, ACL hooks, fiemap, and fileattr get/set.
- `ext2_dio_read_iter()` and `ext2_dio_write_iter()` implement iomap-based direct I/O.
- DAX helpers under `CONFIG_FS_DAX` implement DAX read/write iterators, page-fault handling, and DAX mmap operations.
- `ext2_fsync()` syncs tracked metadata buffers through `mmb_fsync()`.

## Control Flow
Reads choose DAX, direct I/O, or generic buffered read based on inode state and `IOCB_DIRECT`. Writes similarly choose DAX, direct I/O, or generic buffered write. Direct writes run generic write checks, mark the kiocb modified, force synchronous completion for extending or unaligned writes, call `iomap_dio_rw()`, and fall back to buffered writes on `-ENOTBLK` or partial remaining data. Failed extending writes call `ext2_write_failed()` to truncate newly allocated blocks.

On open, files are marked capable of direct I/O and quota file open handling runs. On release, the last writable `struct file` discards block reservations under `truncate_mutex`. Fsync writes metadata buffer tracking and reports filesystem errors on metadata I/O failure. DAX faults coordinate pagefault freezing, timestamp updates, mapping invalidation locking, and `dax_iomap_fault()`.

## Dependencies
The file depends on pagemap, DAX, file locks, quotas, iomap, UIO, buffer heads, local `ext2.h`, `xattr.h`, `acl.h`, and `trace.h`. It depends heavily on `ext2_iomap_ops`, `ext2_aops`/DAX aops, `ext2_discard_reservation()`, `ext2_write_failed()`, and inode/fileattr helpers from other ext2 files.

## Integration Points
- `inode.c` calls `ext2_set_file_ops()` to attach these operation tables to regular inodes and selects DAX or non-DAX address-space operations.
- `namei.c` calls `ext2_set_file_ops()` for newly created files and tmpfiles.
- `ioctl.c` provides the ioctl handlers installed here.
- Allocation/writeback integration goes through `ext2_iomap_ops` and metadata buffer tracking in `ext2_inode_info`.

## Risks
- Direct I/O to holes inside `i_size` falls back to buffered I/O to avoid stale data exposure; changing this behavior is data-integrity sensitive.
- Extending direct/DAX writes must update `i_size` at the correct time to avoid races with buffered reads or stale cache invalidation.
- DAX fault lock ordering is documented in the file and must be preserved to avoid deadlocks.
- Reservation discard on release only applies to writable file instances; reservation lifetime bugs can reduce allocation locality or leak reservation windows.
- Fsync metadata errors are reported generically because exact metadata-buffer attribution is limited.

## Test/Build Signals
- Tests should cover buffered, direct, partial direct fallback, unaligned direct writes, extending writes, fsync error reporting, and reservation cleanup on close.
- DAX configurations should test DAX read/write/fault paths, mmap setup, and truncation/zeroing interactions through iomap.
- Tracepoints around direct I/O provide runtime instrumentation for begin/end and buffered fallback paths.
- Build matrices should include `CONFIG_FS_DAX`, `CONFIG_COMPAT`, ACL, and xattr combinations.
