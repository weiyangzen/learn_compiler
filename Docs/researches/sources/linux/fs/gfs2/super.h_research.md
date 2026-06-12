# Research: sources/linux/fs/gfs2/super.h

## Purpose
`super.h` declares the superblock-level GFS2 interface shared by mount, statfs, sysfs, recovery, xattr, and inode code. It also records supported on-disk filesystem format bounds.

## Important APIs/data structures
The header defines `GFS2_FS_FORMAT_MIN` as `1801` and `GFS2_FS_FORMAT_MAX` as `1802`. It declares journal index functions, statfs helpers, read-write/read-only transitions, freeze worker entry, local statfs inode helpers, `free_sbd`, filesystem type objects, export/dentry/super operations, and xattr handler arrays for minimum and maximum filesystem formats.

## Control flow
Users of this header generally follow mount lifecycle phases: initialize or locate journal/statfs metadata, call `gfs2_make_fs_rw` when writable access is safe, use `gfs2_statfs_change` and `gfs2_statfs_sync` while mounted, and call `gfs2_make_fs_ro` or VFS `put_super` cleanup on shutdown. Format-sensitive xattr code selects handler tables through the exported handler pointers.

## Dependencies
The declarations assume GFS2 core structures such as `gfs2_sbd`, `gfs2_jdesc`, and `gfs2_statfs_change_host`, plus VFS objects including `super_block`, `buffer_head`, `inode`, `file_system_type`, `export_operations`, `super_operations`, and `dentry_operations`.

## Integration points
`super.h` is the contract between `super.c` and mount/setup code, sysfs code, xattr handling, and any module registration file defining `gfs2_fs_type` or `gfs2meta_fs_type`. The xattr handler declarations connect superblock format selection to `xattr.c`.

## Risks
The format constants constrain feature compatibility; changing them affects xattr type validity and mount acceptance. The inline `gfs2_jindex_size` reads the journal list without locking and is suitable only where the caller already has a stable context or accepts approximate size.

## Test/build signals
Build failures will show up as prototype mismatches with `super.c`, mount code, or xattr registration. Runtime signals include format negotiation, statfs initialization, sysfs online events, and filesystem type registration.
