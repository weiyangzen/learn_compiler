# Research: sources/linux/fs/overlayfs/file.c

## Purpose

This file implements overlayfs regular file operations. It opens and caches real backing files, performs copy-up on write-capable opens when needed, forwards read/write/seek/mmap/fsync/fallocate/splice/copy/clone/dedupe/flush operations to the appropriate real file under overlay credentials, and keeps overlay inode attributes synchronized with backing inode changes.

## Important APIs/Data Structures

- `struct ovl_file` stores the initially opened `realfile` and a lazily opened `upperfile` for post-copy-up access.
- `ovl_open()` verifies lowerdata, triggers copy-up when open flags require it, opens the real data path, and stores `struct ovl_file` in `file->private_data`.
- `ovl_real_file()` and `ovl_real_file_path()` resolve the current backing file, opening upperfile lazily if the original realfile no longer matches the desired data path.
- File operation callbacks include `ovl_read_iter()`, `ovl_write_iter()`, `ovl_llseek()`, `ovl_fsync()`, `ovl_mmap()`, `ovl_fallocate()`, `ovl_copy_file_range()`, `ovl_remap_file_range()`, and splice helpers.
- `ovl_file_operations` exports the VFS regular file operation table.

## Control Flow

Open verifies data origin, calls `ovl_maybe_copy_up()` for write/truncate cases, strips creation-only flags before opening the real file, and opens the current realdata path with mounter credentials after permission checks. Later operations call `ovl_real_file()` to resolve the correct real file. If metacopy or later copy-up means the original file no longer matches the desired path, a cached upper file is opened with `cmpxchg_release()` so concurrent users share it.

Reads and splices use backing-file helpers with an accessed callback. Writes, splice writes, fallocate, and copy/clone operations lock the overlay inode, refresh attributes, remove privileges where required, forward to the real file, and update overlay attributes after success. Fsync only syncs upper objects and avoids lower read-only sync errors. Dedupe refuses to copy up solely for dedupe when either side lacks an upper inode.

## Dependencies

The file depends on Linux file, filelock, mount, xattr, uio, security, and backing-file helpers. It calls overlayfs copy-up, lowerdata verification, path resolution, credential, attribute-copy, sync-policy, and directory-real-file helpers. It uses VFS helpers for seek, fsync, fallocate, file range copy/clone/dedupe, and flush.

## Integration Points

`inode.c` installs `ovl_file_operations` for regular file inodes. `dir.c` uses `ovl_file_alloc()`/`ovl_file_free()` during tmpfile creation. `copy_up.c` determines when a file gains upper data, which affects `ovl_real_file_path()` and fsync behavior. Overlay mount sync settings influence write and fsync flags.

## Risks

The cached realfile can become stale relative to the current data path after copy-up or metacopy transitions, so realfile verification is essential. Flag propagation must avoid passing `O_TRUNC` and creation flags to lower opens incorrectly. Locking around writes and seeks must keep overlay `f_pos` and attributes consistent. Dedupe semantics intentionally differ from write/copy because copy-up would defeat deduplication.

## Test/Build Signals

Runtime signals include read-only opens from lower data, write opens causing copy-up, metacopy write transition to upper data, llseek including `SEEK_DATA`/`SEEK_HOLE`, mmap access time updates, fsync of upper-only and merge objects, fallocate privilege stripping, splice read/write, copy_file_range, clone, dedupe refusal without upper inodes, flag changes after `fcntl(F_SETFL)`, and flush forwarding to backing files.
