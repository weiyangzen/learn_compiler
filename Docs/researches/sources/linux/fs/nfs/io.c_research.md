# Research: sources/linux/fs/nfs/io.c

## Purpose
`io.c` coordinates mutual exclusion between buffered I/O and direct I/O on NFS inodes. It provides small entry/exit helpers used by file read/write/direct paths to set or clear `NFS_INO_ODIRECT` while holding `inode->i_rwsem` in the correct mode.

## Important APIs/Data Structures
- `nfs_start_io_read()` and `nfs_end_io_read()` bracket buffered reads.
- `nfs_start_io_write()` and `nfs_end_io_write()` bracket buffered writes and are exported.
- `nfs_start_io_direct()` and `nfs_end_io_direct()` bracket direct I/O.
- `nfs_block_buffered()` sets `NFS_INO_ODIRECT` and flushes buffered state with `nfs_sync_mapping()`.
- `nfs_file_block_o_direct()` is declared inline in `internal.h` and clears `NFS_INO_ODIRECT` while waiting for direct I/O to drain.

## Control Flow
Buffered reads optimistically take `i_rwsem` for read and proceed if `NFS_INO_ODIRECT` is clear. If direct I/O is active, the read path drops the shared lock, takes the write lock, clears/direct-drains with `nfs_file_block_o_direct()`, then downgrades back to read lock. Buffered writes take the write lock immediately and clear direct I/O state. Direct I/O mirrors the read logic: it first takes a read lock and proceeds if `NFS_INO_ODIRECT` is already set; otherwise it switches to write lock, calls `nfs_block_buffered()`, and downgrades.

## Dependencies
The file depends on Linux inode locking, NFS inode flags via `NFS_I()`, and mapping synchronization through NFS core helpers declared in included headers. It relies on `internal.h` for `nfs_file_block_o_direct()`.

## Integration Points
File operations declared in `internal.h` should call these helpers before entering buffered or direct data paths. The state bit is also consulted by `nfs_file_io_is_buffered()` in `internal.h`.

## Risks
Lock pairing is critical: every successful `nfs_start_io_read()` and `nfs_start_io_direct()` requires `up_read()` via the corresponding end helper, while writes require `up_write()`. Interruptible lock acquisition returns errors that callers must honor. Incorrect manipulation of `NFS_INO_ODIRECT` can allow stale page cache data, direct/buffered overlap, or deadlocks around `i_rwsem`.

## Test/Build Signals
Build coverage is ordinary NFS client compilation. Runtime signals should include buffered read/write workloads, `O_DIRECT` workloads, transitions between buffered and direct I/O, signal interruption of blocked I/O, and writeback/page-cache consistency checks.
