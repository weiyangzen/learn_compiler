# Research: sources/linux/fs/ext4/file.c

## Purpose
`file.c` implements ext4 regular-file operations: reads, writes, mmap preparation, DAX faults, open/release handling, seek-hole/data, splice read, and the file and inode operation tables exposed to the VFS. It is the main bridge between generic VFS file I/O and ext4-specific allocation, journaling, verity, encryption, DAX, direct I/O, and quota behavior.

## Important APIs and Data Structures
The principal VFS tables are `ext4_file_operations` and `ext4_file_inode_operations`. Important entry points include `ext4_file_read_iter()`, `ext4_file_write_iter()`, `ext4_file_mmap_prepare()`, `ext4_file_open()`, `ext4_release_file()`, and `ext4_llseek()`.

Read helpers include `ext4_should_use_dio()`, `ext4_dio_read_iter()`, `ext4_dax_read_iter()`, and `ext4_file_splice_read()`. Write helpers include `ext4_generic_write_checks()`, `ext4_write_checks()`, `ext4_buffered_write_iter()`, `ext4_dio_write_checks()`, `ext4_dio_write_iter()`, `ext4_dax_write_iter()`, `ext4_handle_inode_extension()`, `ext4_inode_extension_cleanup()`, and `ext4_dio_write_end_io()`. The file also defines DAX and normal `vm_operations_struct` instances.

The code uses `struct kiocb`, `struct iov_iter`, inode `i_rwsem`, iomap operations, DAX helpers, orphan-list journal handles, ext4 inode state flags, and VFS file mode flags such as `FMODE_CAN_ODIRECT`, `FMODE_NOWAIT`, and `FMODE_CAN_ATOMIC_WRITE`.

## Control Flow
Reads reject forced shutdowns, skip atime for zero-length reads, dispatch to DAX if enabled, to direct I/O if requested and supported, otherwise to generic buffered reads. Direct reads lock the inode shared and fall back to buffered I/O when ext4 features make DIO unsupported, but intentionally allow misaligned DIO to return the traditional error behavior when the file otherwise supports DIO.

Buffered writes reject NOWAIT, take the inode lock exclusively, run generic and ext4-specific write checks, zero stale data when writing beyond EOF, perform generic buffered write, unlock, and sync if requested. Direct writes start optimistically with a shared inode lock for overwrites, upgrade to exclusive locking for extending, non-overwrite, security-changing, or risky unaligned unwritten I/O, add the inode to the orphan list for extending writes, run `iomap_dio_rw()`, convert unwritten extents in end I/O, update inode size, clean up orphan state, and optionally complete leftovers via buffered I/O. DAX writes follow a similar exclusive-lock and orphan pattern around `dax_iomap_rw()`.

Mmap preparation rejects emergency or forced-shutdown states, checks synchronous mapping support, sets DAX or page-cache vm ops, and updates access time. Open samples the mount path into the superblock once, runs fscrypt and fsverity open checks, attaches a journal inode for writers, enables atomic write mode when supported, and sets NOWAIT and O_DIRECT capability flags. Release flushes delayed allocation on close, discards preallocations for the last writer, and frees directory htree private state.

## Dependencies
The file depends on Linux VFS, iomap, DAX, quota, file locking, mmap, and writeback helpers. Ext4 dependencies include `ext4.h`, `ext4_jbd2.h`, xattr, ACL, truncate, allocation and extent mapping helpers, orphan-list helpers, fsverity and fscrypt hooks, ioctl/fallocate/fiemap implementations, and `ext4_sync_file()` from `fsync.c`.

## Integration Points
The VFS calls this file through the operation tables. The iomap layer calls ext4 iomap ops for DIO, DAX, seek-hole, and seek-data. Journal and orphan-list code provide crash consistency for extending writes. `fsync.c` supplies `.fsync`; ioctl, fallocate, xattr, ACL, getattr, setattr, and fiemap code are linked through operation tables. Fast commit is indirectly affected because write paths call inode dirtying and mapping helpers that track modified ranges elsewhere.

## Risks
The most sensitive logic is direct I/O locking. Unaligned or unwritten overlapping direct writes can corrupt data if they run concurrently because partial-block zeroing can race. Extending writes must keep orphan-list state correct until on-disk size catches up. Fallback from direct to buffered I/O must preserve direct-I/O semantics by writing back and invalidating page cache for fallback ranges.

DAX page faults must avoid journaling copy-on-write faults and must finish synchronous faults correctly. Atomic write support is guarded by size and generic validation, and buffered fallback for atomic DIO is explicitly warned against.

## Test and Build Signals
Build coverage includes VFS operation table type checks and conditional DAX compilation. Runtime tests should cover buffered and direct reads/writes, misaligned DIO, overwrites versus extending writes, unwritten extent conversion, orphan cleanup after failed extending DIO/DAX, atomic write validation, NOWAIT behavior, DAX mmap faults, forced shutdown rejection, fscrypt/fsverity opens, `SEEK_HOLE` and `SEEK_DATA`, and last-writer preallocation cleanup.
