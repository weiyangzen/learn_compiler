# Research: sources/linux/fs/jfs/xattr.c

## Purpose
`xattr.c` implements JFS extended attribute storage, retrieval, listing, mutation, namespace mapping, xattr handlers, and security xattr initialization. It supports inline EA lists in the inode and extent-backed EA lists stored through metapages.

## Important APIs and Data Structures
`struct ea_buffer` tracks the working EA list, storage type, possible replacement descriptor, metapage, and maximum buffer size. Flags include `EA_INLINE`, `EA_EXTENT`, `EA_NEW`, and `EA_MALLOC`.

Internal helpers include `ea_write_inline`, `ea_write`, `ea_read_inline`, `ea_read`, `ea_get`, `ea_release`, and `ea_put`. Main exported or handler-facing functions include `__jfs_setxattr`, `__jfs_getxattr`, `jfs_listxattr`, `jfs_xattr_get`, `jfs_xattr_set`, OS/2-specific get/set handlers, `jfs_xattr_handlers`, and `jfs_init_security` when security support is configured.

JFS EA data is represented by `struct jfs_ea_list` containing a total size and a sequence of `struct jfs_ea` records with name length, value length, null-terminated name, and value bytes.

## Control Flow
Read paths take `xattr_sem` for reading, call `ea_get` to materialize the EA list from inline storage, an existing metapage, or a malloc buffer, validate list size, scan entries with `FIRST_EA`, `NEXT_EA`, and `END_EALIST`, then copy the requested value or listed names.

Write paths begin a transaction in `__jfs_xattr_set`, lock the inode commit mutex, and call `__jfs_setxattr`. That function takes `xattr_sem` for writing, loads the current list, computes the new list size while respecting `XATTR_CREATE` and `XATTR_REPLACE`, reallocates through `ea_get` if the current buffer is too small, removes any old entry, appends the new entry if `value` is non-null, and commits storage changes with `ea_put`.

`ea_put` writes new inline or extent-backed storage, journals descriptor replacement with `txEA`, invalidates old EA metapages, updates quota accounting, and updates ctime. Namespace handling exposes unknown on-disk prefixes as `os2.*` on list and strips the `os2.` prefix for OS/2 handler access.

## Dependencies
The file depends on Linux xattr, security, capability, quota, slab, and POSIX ACL xattr headers. JFS dependencies include inode inline areas, dmap allocation/freeing, metapage IO, transaction EA logging, superblock geometry, dinode descriptors, and ACL/security integration.

## Integration Points
`super.c` installs `jfs_xattr_handlers` into `sb->s_xattr`. `namei.c` calls `jfs_init_security` and symlink/directory operation tables expose `jfs_listxattr`. File and inode setattr paths outside this file rely on the same JFS inode xattr state.

## Risks
EA list parsing is sensitive to corrupted sizes and malformed entry boundaries; the code has explicit `-EIO` and `-EUCLEAN` checks but still operates on packed data. Storage transitions between inline, extent, and malloc-backed rewrite paths must free old blocks and quota exactly once. Value length is limited by the 16-bit on-disk field, so `value_len >= USHRT_MAX` returns `-E2BIG`.

## Test/Build Signals
Build signals include handler registration and optional `CONFIG_JFS_SECURITY` support. Runtime signals include setting, replacing, removing, getting, and listing `user.*`, `trusted.*`, `security.*`, and `os2.*` attributes; permission-filtered trusted listing; inline-to-extent growth; extent-to-empty removal; quota exhaustion; and security label initialization during inode creation.
