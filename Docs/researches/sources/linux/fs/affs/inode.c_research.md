# Research: sources/linux/fs/affs/inode.c

## Purpose
Creates, reads, writes, updates, and evicts AFFS inodes. It translates AFFS header/tail metadata into VFS inode fields and coordinates truncation/freeing on deletion.

## Important APIs/data structures
- `affs_iget()` reads a header block and builds a VFS inode.
- `affs_write_inode()` writes metadata back into the on-disk tail/root tail.
- `affs_setattr()` validates and applies chmod/chown/truncate/time changes.
- `affs_evict_inode()` syncs or frees inode-associated blocks and caches.
- `affs_new_inode()` allocates a new header block and initializes in-memory AFFS inode fields.
- `affs_add_entry()` formats a header/link block and inserts it into a directory hash.

## Control flow
`affs_iget()` uses `iget_locked()`, reads the block, verifies checksum/type, applies uid/gid override or MUFS mapping, converts protection to mode, selects operations based on subtype, sets size/block counts for files, and unlocks the inode. Writeback skips unlinked inodes, reads the header, writes size/protection/date/uid/gid, fixes checksum, marks metadata dirty, and frees preallocations. `affs_setattr()` rejects changes masked by mount options, performs truncate through `affs_truncate()`, copies attributes, and marks dirty. Eviction truncates deleted files and frees the header block after cache cleanup.

## Dependencies
Depends on `amigaffs.c` conversion/checksum helpers, `bitmap.c` allocation, `file.c` truncation/preallocation, `namei.c` directory insertion, VFS inode lifecycle, credentials, and metadata buffer tracking.

## Integration points
Mount root creation calls `affs_iget()`. Name creation/link/symlink/mkdir call `affs_new_inode()` and `affs_add_entry()`. Superblock operations call write/evict callbacks.

## Risks
Subtype handling must reject unsupported link-file inode reads while preserving disabled link-to-directory behavior. Mount options can force uid/gid/mode and make chmod/chown appear successful or fail quietly. New inode allocation has multiple cleanup paths that must free allocated blocks. Eviction frees the inode header only when link count reaches zero.

## Test/build signals
Tests should read existing files, dirs, symlinks, create new objects, chmod/chown under all override/protect/quiet options, truncate files, unlink open files, and verify metadata checksums after sync.
