# Research: sources/linux/fs/xfs/xfs_symlink.h

## Purpose
`xfs_symlink.h` declares the kernel-internal XFS symlink operations implemented in `xfs_symlink.c`. It provides the narrow interface for creating symlinks, reading symlink targets, and cleaning up symlink storage during inode inactivation.

## Important APIs/Data Structures
- `xfs_symlink(struct mnt_idmap *idmap, struct xfs_inode *dp, struct xfs_name *link_name, const char *target_path, umode_t mode, struct xfs_inode **ipp)`.
- `xfs_readlink(struct xfs_inode *ip, char *link)`.
- `xfs_inactive_symlink(struct xfs_inode *ip)`.
- Forward-used structures include `struct xfs_inode`, `struct xfs_name`, and `struct mnt_idmap`.

## Control Flow
The header has no runtime flow. It exposes the three symlink entry points for callers in the XFS VFS operation and inode lifecycle paths. Callers pass locked or lockable XFS inode objects as required by the implementation in `xfs_symlink.c`.

## Dependencies
This header depends on the surrounding XFS include environment for definitions of `struct xfs_inode`, `struct xfs_name`, `umode_t`, and `struct mnt_idmap`. Its include guard prevents duplicate declarations.

## Integration Points
The declarations connect symlink logic to XFS inode operations, readlink handling, and inactive inode cleanup. The implementation integrates with transactions, directory updates, quotas, parent pointers, and remote symlink helpers.

## Risks
The function contracts are not documented in the header, so lock ownership, buffer sizing, and lifetime expectations must be inferred from callers and implementation. Callers must provide a target buffer large enough for `xfs_readlink` to copy the on-disk target plus terminator.

## Test/Build Signals
Build signals are any XFS object file using symlink entry points. Runtime signals are the same symlink create, readlink, and inactive cleanup paths covered by `xfs_symlink.c`.
