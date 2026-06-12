# Research: sources/linux/fs/ntfs/ea.h

## Purpose

`ea.h` declares the NTFS extended-attribute, WSL metadata, xattr, and optional POSIX ACL interface. It lets inode and file-operation code use EA-backed Linux metadata without depending on the internals of `$EA` record packing.

## Important APIs/data structures

- `NTFS_EA_UID`, `NTFS_EA_GID`, and `NTFS_EA_MODE` are bit flags selecting which WSL metadata EAs to write.
- `ntfs_xattr_handlers[]` is the exported VFS xattr handler table.
- `ntfs_ea_set_wsl_not_symlink()` is declared as a WSL EA helper, although it is not implemented in the reviewed `ea.c` file.
- `ntfs_ea_get_wsl_inode()` loads WSL metadata EAs into a VFS inode and optional device value.
- `ntfs_ea_set_wsl_inode()` writes WSL metadata EAs from a VFS inode and optional device value.
- `ntfs_listxattr()` is the inode-operation listxattr hook.
- Under `CONFIG_NTFS_FS_POSIX_ACL`, `ntfs_get_acl()`, `ntfs_set_acl()`, and `ntfs_init_acl()` expose ACL operations; otherwise `ntfs_get_acl` and `ntfs_set_acl` are `NULL`.

## Control flow

The header has no runtime control flow. Its conditional ACL section controls whether inode-operation tables compile with real ACL callbacks or null hooks.

## Dependencies

The declarations depend on kernel xattr handler types, VFS inode/dentry types, `dev_t`, `mode_t`, little-endian integer typedefs, idmapped mount types for ACL calls, and POSIX ACL definitions when ACL support is enabled.

## Integration points

`file.c` uses `ntfs_listxattr`, `ntfs_get_acl`, and `ntfs_set_acl` in inode-operation tables and calls `ntfs_ea_set_wsl_inode()` from setattr. `inode.c` uses `ntfs_ea_get_wsl_inode()` while constructing inodes and `ntfs_ea_set_wsl_inode()` indirectly through ACL/mode updates. Superblock setup can register `ntfs_xattr_handlers[]` so Linux xattr syscalls reach `ea.c`.

## Risks

The declaration of `ntfs_ea_set_wsl_not_symlink()` has no matching definition in `ea.c` in this subset, so either another source file must provide it or the declaration is stale. The ACL fallback macros make `.get_acl` and `.set_acl` null, so callers must not assume the functions exist without config guards. The bit flags start at `BIT(1)` rather than `BIT(0)`, which is harmless but requires callers to use the named constants.

## Test/build signals

Build signals should include both ACL-enabled and ACL-disabled NTFS builds, plus a symbol check for `ntfs_ea_set_wsl_not_symlink()` if any object references it. Runtime signals are xattr listing/get/set, WSL metadata preservation on chmod/chown/mknod-style operations, and ACL syscall behavior matching the configured build.
