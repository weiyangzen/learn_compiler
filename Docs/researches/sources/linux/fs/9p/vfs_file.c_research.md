# Research: sources/linux/fs/9p/vfs_file.c

## Purpose
Implements 9P regular-file operations including open, read/write integration, mmap, fsync, and local/remote locking.

## Important APIs/data structures
Key APIs include `v9fs_file_open`, `v9fs_file_lock`, `v9fs_file_do_lock`, `v9fs_file_getlock`, `v9fs_file_flock_dotl`, `v9fs_file_fsync_dotl`, operation tables `v9fs_file_operations` and `v9fs_file_operations_dotl`, and mmap VM operations. It uses p9 fid modes, lock protocol structs, and cache flags.

## Control flow
Open clones or reuses a fid, translates Linux flags to legacy or dotl open modes, attempts O_RDWR for writeback cache on write-only opens, opens the fid remotely, handles append for legacy protocol, uses FS-Cache cookies, annotates fid cache modes, and adds it to the inode open-fid list. Locking flushes/invalidates pages for local locks and uses 9P dotl lock/getlock calls for remote lock semantics. Fsync delegates to server sync for dotl.

## Dependencies
Depends on VFS file/lock/mmap APIs, p9 client open/lock/fsync calls, fid management, netfs/pagecache helpers, and cache support.

## Integration points
Operation tables are assigned by inode initialization in `vfs_inode.c` and dotl inode code. Address-space operations rely on open fids registered here for buffered I/O and writeback.

## Risks
Cache correctness is sensitive to open mode translation, writeback O_RDWR fallback, O_APPEND behavior, and direct/sync flags. Remote lock status mapping and retry loops must avoid leaking server-allocated client IDs. Missing open-fid registration breaks writeback.

## Test/build signals
Runtime signals include open/read/write/mmap/fsync behavior under legacy and dotl protocols, writeback-cache writes from write-only opens, and POSIX/flock lock tests against a 9P server.
