# Research: sources/linux/fs/overlayfs/inode.c

## Purpose

This file implements overlayfs inode operations and inode identity management. It handles setattr, getattr/stat mapping, permissions, symlink reads, POSIX ACL get/set, timestamp updates, fiemap, file attributes, inode operation tables, lockdep annotation, inode-number mapping, nlink accounting for indexed hardlinks, inode cache lookup, trap inodes, and overlay inode creation/initialization.

## Important APIs/Data Structures

- `ovl_setattr()` copies up as needed and applies attribute changes to the upper real inode.
- `ovl_getattr()` reports overlay stat data, maps device/inode numbers, handles metacopy block accounting, and adjusts directory and indexed nlink values.
- `ovl_permission()` checks both overlay inode permissions under caller credentials and real inode permissions under mounter credentials.
- POSIX ACL helpers include `ovl_get_acl_path()`, `do_ovl_get_acl()`, and `ovl_set_acl()`.
- Fileattr helpers include `ovl_real_fileattr_get()`, `ovl_real_fileattr_set()`, `ovl_fileattr_get()`, and `ovl_fileattr_set()`.
- `ovl_fill_inode()`, `ovl_inode_init()`, `ovl_new_inode()`, `ovl_lookup_inode()`, `ovl_get_trap_inode()`, and `ovl_get_inode()` manage overlay inode setup and cache identity.
- Operation tables include file, symlink, special inode operations, and `ovl_aops`.

## Control Flow

Setattr validates with `setattr_prepare()`, chooses metadata or full-data copy-up for size changes, obtains upper write access for truncate, strips `ATTR_FILE` and `ATTR_OPEN`, applies changes to the real upper inode under overlay credentials, and copies attributes back to the overlay inode. Getattr queries the current real path, fills statx attributes from overlay flags, optionally queries lower origin or lowerdata to preserve stable inode/block accounting, maps dev/ino through samefs/xino/pseudo-dev rules, normalizes merged directory nlink, and reports overlay nlink for indexed files.

ACL get paths choose the real inode/path carefully for RCU versus non-RCU access and clone ACLs before applying idmapped mount translations. ACL set may first verify a lower ACL exists, copy up if needed, then set or remove the ACL on the upper real dentry. `ovl_get_inode()` chooses whether to hash by upper or lower inode, reuses cached inodes when verified, initializes flags and nlink values, checks whiteout/protection metadata, and unlocks new inodes.

## Dependencies

The file depends on Linux inode, xattr, fileattr, security, namei, POSIX ACL, fiemap, and lockdep facilities. It relies on overlayfs path selection, real inode accessors, copy-up, xattr wrappers, credential switching, index/nlink helpers, dentry entry structures, and superblock configuration such as samefs/xino/NFS export/metacopy.

## Integration Points

`dir.c` creates new overlay inodes with `ovl_new_inode()` and obtains instantiated inodes with `ovl_get_inode()`. `file.c` depends on file inode operation tables and `ovl_copyattr()` effects visible through this file. `copy_up.c` calls fileattr helpers, nlink helpers, and updates inode state after creating upper objects. `export.c` uses `ovl_lookup_inode()` to decode file handles into cached overlay aliases.

## Risks

Stable inode identity is subtle. Hashing by lower versus upper depends on index state, hardlink counts, NFS export, and whether copy-up may break hardlinks. Stat dev/ino mapping must avoid collisions while preserving copy-up stability where promised. ACL idmapping must clone before mutation to avoid corrupting lower filesystem cached ACLs. Fileattr protection stores immutable/append-only state in overlay metadata while also clearing or merging real flags, so divergence can cause permission or copy-up failures.

## Test/Build Signals

Runtime signals include chmod/chown/truncate on lower and upper files, stat before and after copy-up, xino-enabled and non-samefs inode numbers, metacopy block reporting, permission checks for write-to-lower requiring read permission for copy-up, symlink readlink, POSIX ACL get/set/remove on idmapped and non-idmapped layers, fileattr get/set for immutable and append-only flags, fiemap forwarding, hardlink nlink preservation with index, and NFS export inode-cache lookup consistency.
