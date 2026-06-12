# Research: sources/linux/fs/sync.c

## Purpose
`sync.c` implements high-level synchronization operations for filesystems, file descriptors, and file ranges. It backs the `sync`, `syncfs`, `fsync`, `fdatasync`, `sync_file_range`, and compatibility variants, and exposes reusable VFS helpers for filesystem and file writeback.

## Important APIs/data structures
Important functions include `sync_filesystem()`, `ksys_sync()`, `emergency_sync()`, `vfs_fsync_range()`, `vfs_fsync()`, `sync_file_range()`, and `ksys_sync_file_range()`. Syscall entry points are `sync`, `syncfs`, `fsync`, `fdatasync`, `sync_file_range`, compat `sync_file_range`, and `sync_file_range2`. The file uses `struct super_block`, `struct file`, address-space mappings, `s_umount`, `s_wb_err`, and the `VALID_FLAGS` mask for range-sync options.

## Control flow
`sync_filesystem()` assumes the caller holds `sb->s_umount`, skips read-only filesystems, starts inode writeback, calls optional filesystem `sync_fs(sb, 0)`, flushes the block device without waiting, performs reliable inode sync, calls optional `sync_fs(sb, 1)`, then waits for the block device. `ksys_sync()` wakes flusher threads, iterates all superblocks for inode and metadata sync, and finally syncs block devices in non-wait and wait phases.

`syncfs(fd)` obtains the file's superblock, locks it read-side, calls `sync_filesystem()`, then reports writeback errors through `errseq_check_and_advance()`. `fsync` and `fdatasync` route through `do_fsync()` and `vfs_fsync_range()`, which call the file operation `fsync` and optionally force lazytime timestamp sync. `sync_file_range()` validates offsets, flags, inode type, and page-cache limits, then performs wait-before, write/flush, and wait-after phases over the requested range.

## Dependencies
The code depends on VFS file descriptor helpers, writeback, block-device sync helpers, superblock iteration from `super.c`, page-cache range writeback and wait APIs, quota/writeback reason constants, and syscall wrappers.

## Integration points
Filesystems provide `super_operations.sync_fs` and `file_operations.fsync`. `super.c` calls `sync_filesystem()` during shutdown and freeze. User space reaches this file through the sync-family syscalls. Emergency paths schedule asynchronous work to run a best-effort sync without blocking atomic contexts.

## Risks
Incorrect lock state around `sync_filesystem()` can race read-only transitions. `sync_file_range()` deliberately does not guarantee metadata persistence or disk-cache flushes, so callers can misuse it as an integrity primitive. Offset overflow and 32-bit page-cache boundary handling are critical. Error reporting depends on both immediate return codes and errseq state.

## Test/build signals
Build coverage is provided by core syscall compilation. Runtime signals include generic fstests for fsync/syncfs, writeback error propagation tests, range-sync tests, read-only/remount scenarios, and shutdown/freeze paths that call `sync_filesystem()`.
