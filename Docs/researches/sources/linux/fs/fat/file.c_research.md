# Research: sources/linux/fs/fat/file.c

## Purpose
`file.c` implements regular-file operations, FAT-specific ioctls, fallocate, fsync, truncate, getattr, and setattr behavior for FAT files.

## Important APIs/Data Structures
- `fat_file_operations` provides read/write/mmap/ioctl/fsync/splice/fallocate hooks.
- `fat_file_inode_operations` provides setattr, getattr, and update_time hooks.
- `fat_generic_ioctl()` handles FAT attribute ioctls, volume id, and FITRIM.
- `fat_fallocate()` preallocates clusters or expands file size.
- `fat_truncate_blocks()` frees cluster chains after a byte offset.
- `fat_getattr()` reports cluster-size block size and optional VFAT birth time.
- `fat_setattr()` validates ownership, mode, size, and timestamp changes.

## Control Flow
Attribute-setting ioctl reads the requested DOS attribute byte, masks immutable on-disk bits, maps read-only to Unix mode through `fat_make_mode()`, checks security hooks, applies `fat_setattr()`, updates `i_attrs`, and marks the inode dirty. FITRIM checks privileges and device discard support, copies the range from userspace, calls `fat_trim_fs()`, and copies back the trimmed length.

Fallocate either allocates clusters while keeping size unchanged or uses `fat_cont_expand()` as an expanding truncate. Truncation invalidates excess `mmu_private`, frees clusters after the rounded cluster count, and flushes if requested by mount options.

## Dependencies
The file depends on `fat.h`, VFS attribute helpers, security hooks, mount write access, fsnotify, block-device discard, metadata-buffer fsync, and cluster helpers from `fatent.c`, `misc.c`, and `inode.c`.

## Integration Points
`inode.c` assigns these operations to regular FAT files. `dir.c` reuses `fat_file_fsync()` for directory fsync. User-visible ioctls expose DOS attributes and volume id. `fat_setattr()` is shared by MS-DOS and VFAT directory inode operations.

## Risks
FAT cannot represent arbitrary Unix mode changes, so `fat_sanitize_mode()` silently drops some mode updates for legacy compatibility. `ATTR_SYS` plus `sys_immutable` requires capability checks. `FALLOC_FL_KEEP_SIZE` allocates clusters without zeroing and relies on eviction cleanup for unused fallocated blocks. Timestamp truncation must preserve FAT granularity and shared ctime/mtime semantics.

## Test/Build Signals
Direct KUnit coverage exists only for timestamp helpers used here. Runtime signals include ioctl tests, chmod/chown behavior under quiet mode, fallocate and truncate tests, fsync behavior, and FITRIM support. Build linkage verifies exported `fat_getattr()`, `fat_setattr()`, and `fat_file_fsync()`.
