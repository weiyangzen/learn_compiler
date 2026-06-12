# Research: sources/linux/fs/squashfs/squashfs_fs_sb.h

## Purpose
Defines SquashFS per-superblock state, including caches, tables, decompressor configuration, mount options, and filesystem geometry.

## Important APIs/Data Structures
- `struct squashfs_cache` tracks cache entries, waiters, spinlock, round-robin position, and block size.
- `struct squashfs_cache_entry` stores a cached decompressed block, refcount, pending/error state, output buffers, and page actor.
- `struct squashfs_sb_info` stores decompressor ops, block-device size, caches, table indexes, metadata-index cache, stream, filesystem tables, counts, flags, and thread limits.

## Control Flow
No direct runtime flow exists, but fields are initialized during `squashfs_fill_super()` and consumed throughout all I/O and parsing paths. Cache entries transition through pending, referenced, and reusable states in `cache.c`.

## Dependencies
Includes `squashfs_fs.h` for table constants and `struct meta_index`. Uses kernel synchronization, wait queue, address-space, and endian types supplied by including contexts.

## Integration Points
This is the central state object reached through `sb->s_fs_info`. It integrates `super.c`, `block.c`, cache code, decompressor thread models, table readers, file read paths, and xattr/export support.

## Risks
Partially initialized `squashfs_sb_info` during failed mount requires careful cleanup; `super.c` handles nullable/ERR pointers. Incorrect cache or table pointers can affect every subsequent read. Thread ops and decompressor stream must match.

## Test/Build Signals
Mount/unmount tests with failures injected at allocation stages are useful for cleanup. Normal runtime signals include correct stats, reads, xattrs, exports, and no leaks at unmount.
