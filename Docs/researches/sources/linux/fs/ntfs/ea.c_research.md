# Research: sources/linux/fs/ntfs/ea.c

## Purpose

`ea.c` implements NTFS extended attributes and their Linux xattr/ACL integration. It reads and writes the NTFS `$EA` and `$EA_INFORMATION` attributes, exposes generic xattr handlers, maps WSL metadata (`$LXUID`, `$LXGID`, `$LXMOD`, `$LXDEV`) to Linux inode fields, supports DOS/NTFS attribute xattrs, and optionally stores POSIX ACLs in NTFS EAs.

## Important APIs/data structures

- `ntfs_ea_get_wsl_inode()` loads uid, gid, mode, and device metadata from WSL EAs into a VFS inode.
- `ntfs_ea_set_wsl_inode()` writes selected uid/gid/mode/device metadata into WSL EAs and optionally returns packed EA size.
- `ntfs_listxattr()` enumerates EA names from `$EA` according to `$EA_INFORMATION.ea_query_length`.
- `ntfs_getxattr()` and `ntfs_setxattr()` implement the single `ntfs_other_xattr_handler` with an empty prefix.
- `ntfs_xattr_handlers[]` registers NTFS xattr handling with the VFS.
- `ntfs_get_acl()`, `ntfs_set_acl()`, and `ntfs_init_acl()` are compiled under `CONFIG_NTFS_FS_POSIX_ACL`.
- `struct ea_attr` and `struct ea_information` are NTFS on-disk EA records from `layout.h`.
- `SYSTEM_DOS_ATTRIB`, `SYSTEM_NTFS_ATTRIB`, and `SYSTEM_NTFS_ATTRIB_BE` are special xattr names that expose file attribute flags.

## Control flow

EA reads start in `ntfs_get_ea()`: it verifies the inode has EAs, reads `$EA_INFORMATION`, uses `ea_query_length` as the authoritative query span, reads `$EA`, locates the named EA with `ntfs_ea_lookup()`, and either reports the value length, copies the value, or returns `-ENODATA`/`-ERANGE`/`-EIO`.

EA writes flow through `ntfs_set_ea()`. It creates `$EA_INFORMATION` if missing, reads existing `$EA` state when present, enforces `XATTR_CREATE` and `XATTR_REPLACE`, removes the old record if replacing, updates `ea_length`, `need_ea_count`, and `ea_query_length`, writes metadata and data through `ntfs_write_ea()`, and appends a new aligned EA record when `val_size` is nonzero. It updates `NInoHasEA` from the resulting query size and marks MFT metadata dirty.

`ntfs_getxattr()` handles the synthetic DOS/NTFS attribute names without entering `$EA`; all other names are looked up under `mrec_lock`. `ntfs_setxattr()` similarly handles attribute-flag updates specially, including `ntfs_new_attr_flags()` for sparse/compressed changes on regular files, then falls back to `ntfs_set_ea()` for normal xattrs.

ACL support converts POSIX ACL xattr blobs through standard kernel helpers. `ntfs_set_acl_ex()` may update `i_mode`, writes the ACL EA, then persists WSL mode EA; on WSL-mode write failure it rolls back the ACL EA and inode mode.

## Dependencies

The file depends on NTFS attribute helpers (`ntfs_attr_readall`, `ntfs_attr_add`, `ntfs_attr_remove`, `ntfs_attr_exist`, `ntfs_attr_truncate`, `ntfs_attr_record_resize`, `ntfs_attr_update_mapping_pairs`), fake attribute inodes and attribute pwrite from `inode.c`, NTFS runlist mapping-pair sizing, VFS xattr APIs, POSIX ACL helpers, inode permission/id helpers, endian conversion, and NTFS inode state flags.

## Integration points

`inode.c` calls `ntfs_ea_get_wsl_inode()` while loading normal inodes when `$EA_INFORMATION` is present. `file.c` calls `ntfs_ea_set_wsl_inode()` from `ntfs_setattr()` to persist chmod/chown changes into WSL-compatible metadata. The xattr handler table is exported to superblock/inode setup. POSIX ACL hooks declared in `ea.h` are assigned in file and special inode operations. Attribute flag xattrs affect NTFS on-disk flags, VFS write permission bits, and filename dirty state for later directory index synchronization.

## Risks

EA record parsing is length-sensitive: malformed `next_entry_offset`, name length, value length, or query length can cause `-EIO` and must not allow out-of-bounds copies. `ntfs_set_ea()` writes `$EA_INFORMATION` before or around `$EA` updates, so partial write failures can leave metadata/data mismatch. Synthetic attribute xattrs use `-ENODATA` for too-small buffers instead of the more typical `-ERANGE`, which callers may not expect. `ntfs_new_attr_flags()` refuses sparse/compressed changes for non-empty nonresident files and must keep attribute-record offsets consistent after resizing. POSIX ACL rollback covers only part of the multi-step update; failures after mode changes are riskier.

## Test/build signals

Build signals include successful compilation with and without `CONFIG_NTFS_FS_POSIX_ACL`. Runtime tests should cover listing, reading, creating, replacing, and deleting EAs; malformed `$EA` boundaries; WSL uid/gid/mode/dev round trips; `system.dos_attrib`, `system.ntfs_attrib`, and big-endian attribute xattrs; sparse/compressed flag toggles on empty and non-empty files; ACL get/set/init paths; shutdown-volume error returns; and persistence after remount.
