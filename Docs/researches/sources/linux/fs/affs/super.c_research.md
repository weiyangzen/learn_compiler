# Research: sources/linux/fs/affs/super.c

## Purpose
Implements AFFS filesystem registration, mount/remount option parsing, superblock discovery, filesystem variant detection, bitmap setup, statfs, inode-cache management, delayed root-block timestamp flushing, and teardown.

## Important APIs/data structures
- `affs_param_spec`, `struct affs_context`, `affs_parse_param()`, and `affs_show_options()` handle mount options.
- `affs_sops` provides inode allocation/free, write/evict, put/sync, statfs, and option display.
- `affs_fill_super()` is the main mount routine.
- `affs_mark_sb_dirty()` queues delayed root-block updates through `sb_work`.
- `affs_fs_type` registers the `affs` block filesystem.

## Control flow
Mount allocates `affs_sb_info`, copies parsed context, scans possible block sizes/root locations for a valid root block, reads the boot signature, sets flags for FFS/OFS/international/MUFS/dircache variants, optionally forces read-only for unsupported dircache writes, initializes the bitmap, reads the root inode, selects dentry ops, and publishes the root dentry/export ops. Remount syncs, flushes delayed work, updates flags/mode/uid/gid/prefix/volume, and initializes or frees bitmaps when read-only state changes. Unmount kills the block superblock, frees bitmap/root/prefix/mutex/sb info.

## Dependencies
Depends on block-device sizing, Kconfig-selected buffer heads, `amigaffs.h` signatures, bitmap and inode helpers, VFS fs_context, delayed work, slab cache, and export operations.

## Integration points
This file ties all AFFS components together. `file.c` and `bitmap.c` call `affs_mark_sb_dirty()`; VFS calls super operations; Kbuild registers this through `module_init()`.

## Risks
Many early error paths after allocating `sbi` or reading `root_bh` return directly; teardown assumptions are important for leak handling. Variant detection changes data block size and execute permissions. Remount copies option state but historically preserves few options, so behavior differs from initial mount. Delayed superblock flush must be canceled before freeing state.

## Test/build signals
Build with `CONFIG_AFFS_FS=m/y`. Runtime tests should mount FFS/OFS/international/MUFS images at different block sizes, verify read-only dircache fallback, remount ro/rw, check `/proc/mounts` options, run statfs, sync, and unload without delayed-work or buffer leaks.
