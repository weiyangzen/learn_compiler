# Research: sources/linux/fs/ntfs/file.c

## Purpose

`file.c` implements NTFS regular-file, symlink, and special-inode VFS operations. It handles open/release, fsync, setattr/getattr, iomap-based buffered and direct I/O, mmap write faults, fiemap, reparse-backed symlink targets, volume ioctls, and fallocate range operations including allocation, hole punching, collapse, and insertion.

## Important APIs/data structures

- `ntfs_file_ops` is the regular file operation table for seek/read/write/fsync/mmap/open/release/splice/ioctl/fallocate/lease.
- `ntfs_file_inode_ops`, `ntfs_symlink_inode_operations`, and `ntfs_special_inode_operations` expose setattr/getattr/xattr/ACL/fiemap/get_link behavior by inode type.
- `ntfs_setattr()` applies size, ownership, mode, timestamp, readonly flag, ACL, and WSL EA updates.
- `ntfs_getattr()` reports NTFS birth time, block count including deferred deallocation, attribute flags, and DIO alignment.
- `ntfs_ioctl()` supports `FS_IOC_SHUTDOWN`, `FS_IOC_GETFSLABEL`, `FS_IOC_SETFSLABEL`, and `FITRIM`.
- `ntfs_fallocate()` dispatches supported fallocate modes and updates metadata timestamps/filename dirtiness.
- `ntfs_empty_file_ops` and `ntfs_empty_inode_ops` are used for internal objects that must not expose VFS operations.

## Control flow

Open rejects shutdown volumes and oversized files on 32-bit page-index systems, then enables NOWAIT and direct-I/O capability. Release trims unused preallocated cluster holes for non-compressed files by locking the inode, MFT record, and runlist, truncating trailing hole runs, updating allocated size, and rewriting mapping pairs.

`ntfs_file_fsync()` waits dirty file pages, writes the base inode when needed, then walks the inode's attributes. It flushes parent directory index allocation inodes for `$FILE_NAME` attributes and flushes dirty nonresident named attributes via fake attribute inodes. It then writes volume bitmaps, MFT metadata, syncs the block device, and issues a flush on success.

`ntfs_setattr()` uses `setattr_prepare()`, marks the volume dirty, handles size changes through `ntfs_setattr_size()`, copies VFS attributes, updates POSIX ACLs after chmod, translates write permissions to `FILE_ATTR_READONLY`, applies mount masks, and writes WSL uid/gid/mode EAs. Size changes reject compressed/encrypted files, wait DIO, call `ntfs_truncate_vfs()`, and zero the partial page gap when extending nonresident data.

Read and write paths are iomap based. Reads reject shutdown and direct I/O on compressed files, enforce block alignment for direct I/O, and otherwise use generic buffered reads. Writes reject encrypted data and direct I/O on compressed data, acquire inode lock or NOWAIT trylock, perform generic write checks and `file_modified()`, mark the volume dirty, snapshot old NTFS sizes, then choose compressed write, direct iomap write with buffered fallback, or buffered iomap write. On synchronous failure it restores initialized/data size where possible.

Fallocate waits for free-cluster accounting, maps the full runlist if needed, marks the volume dirty, rejects compressed/encrypted files, waits DIO, optionally locks mapping invalidation, and dispatches to allocate, punch, collapse, or insert helpers. Punching zeroes partial clusters then deallocates whole clusters; collapse and insert require cluster-aligned ranges and mutate nonresident runlists under `mrec_lock`.

## Dependencies

The file depends on NTFS allocation and runlist code (`lcnalloc`, `bitmap`, nonresident range helpers), NTFS iomap operations, attribute truncate/fallocate helpers, EA/ACL helpers, reparse helpers, volume label and shutdown functions, Linux VFS writeback and locking, filemap invalidation, direct I/O, splice, fiemap, block discard, and capability/user-copy APIs.

## Integration points

`inode.c` selects these operation tables for normal files, symlinks, and special inodes. `ea.c` provides xattr/ACL and WSL metadata persistence used by setattr and operation tables. `dir.c` reuses `ntfs_ioctl()` for directory ioctls. Inode writeback in `inode.c` consumes `NInoSetFileNameDirty()` and dirty flags set here to synchronize `$FILE_NAME` entries in parent indexes.

## Risks

Compressed and encrypted support is intentionally incomplete across size changes, direct I/O, mmap write, fallocate, and writes. Direct-write fallback invalidates cached pages and must maintain size correctly through `ntfs_file_write_dio_end_io()`. Error rollback after partial writes restores sizes but may not undo every allocation or page-cache side effect. Preallocation trim manipulates trailing `LCN_HOLE` runs and can null the runlist on rollback failure. Range operations require precise cluster/page alignment and correct page-cache invalidation before runlist mutation. Fsync is broad and best-effort for some secondary attributes/parents.

## Test/build signals

Build should resolve all iomap, fallocate, ioctl, EA/ACL, and reparse references. Runtime coverage should include buffered and direct reads/writes, NOWAIT lock failure, compressed/encrypted rejection paths, mmap shared write setup, setattr truncate/extend with partial-page zeroing, chmod/chown WSL EA persistence, fsync with hard links and named streams, volume label and trim ioctls with permission checks, fallocate allocate/punch/collapse/insert modes, preallocation trim on close, and crash/fault injection during writeback and range mutation.
