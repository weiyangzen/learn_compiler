# Research: sources/linux/fs/netfs/locking.c

## Purpose
`locking.c` arbitrates buffered and direct I/O modes for netfs inodes. It uses `i_rwsem`, direct-I/O counters, and `NETFS_ICTX_ODIRECT` to prevent unsafe overlap between pagecache operations and O_DIRECT.

## Important APIs/Data Structures
- Exports `netfs_start_io_read()`, `netfs_end_io_read()`, `netfs_start_io_write()`, `netfs_end_io_write()`, `netfs_start_io_direct()`, and `netfs_end_io_direct()`.
- Internal helpers `netfs_inode_dio_wait_interruptible()`, `netfs_block_o_direct()`, and `netfs_block_buffered()` transition between buffered and direct modes.
- Uses `struct netfs_inode`, inode `i_rwsem`, `inode_dio_*` helpers, `filemap_fdatawait()`, and `unmap_mapping_range()`.

## Control Flow
Buffered read starts optimistically with a shared `i_rwsem`; if direct mode is active, it upgrades through exclusive locking, clears `NETFS_ICTX_ODIRECT`, waits for DIO completion, then downgrades. Buffered write takes exclusive lock first, blocks direct I/O, then downgrades for the operation. Direct I/O starts with a shared lock when direct mode is already set; otherwise it takes exclusive lock, sets direct mode, unmaps/waits pagecache data, then downgrades. End functions release the shared lock.

## Dependencies
Depends on Linux inode locking, DIO wait helpers, mapping invalidation/wait APIs, and `struct netfs_inode` flags from public netfs headers.

## Integration Points
Public netfs buffered and direct read/write entry points wrap their data path with these helpers. Filesystems using netfs helpers rely on these functions for coherent serialization around truncation, buffered writes, reads, and O_DIRECT.

## Risks
Lock acquisition is interruptible/killable and can return `-ERESTARTSYS`, so callers must propagate or restart correctly. Incorrect pairing of start/end helpers leaves `i_rwsem` held or prematurely released. Direct-mode transition waits for pagecache writeback; errors from `filemap_fdatawait()` clear the direct flag and must prevent DIO from proceeding.

## Test/Build Signals
Build depends on `CONFIG_NETFS_SUPPORT` public definitions. Runtime tests should exercise concurrent buffered reads, buffered writes, truncation, and O_DIRECT, including interrupted waits and pagecache writeback error propagation.
