# Research: sources/linux/fs/xfs/libxfs/xfs_inode_util.h

## Purpose
Declares inode utility interfaces for flag conversion, inode creation initialization, timestamp logging flags, unlinked-list updates, link count changes, and inode uninitialization.

## Important APIs and Data Structures
Defines `struct xfs_icreate_args` with idmap, parent inode, device number, mode, and creation flags. Defines `XFS_ICREATE_TMPFILE`, `XFS_ICREATE_INIT_XATTRS`, `XFS_ICREATE_UNLINKABLE`, and `XFS_ICHGTIME_*` flags. Declares `xfs_flags2diflags`, `xfs_flags2diflags2`, `xfs_dic2xflags`, `xfs_ip2xflags`, `xfs_get_initial_prid`, `xfs_trans_ichgtime`, `xfs_inode_init`, `xfs_inode_uninit`, `xfs_iunlink`, `xfs_iunlink_remove`, `xfs_droplink`, and `xfs_bumplink`.

## Control Flow
The header itself has no runtime flow. Its comments define creation-context behavior: detached or tree-root files use root ownership defaults, while normal children require a valid idmap for group inheritance semantics.

## Dependencies
Depends on VFS idmapping types, XFS inode and transaction types, per-AG state, and `struct xfs_icluster`. Implementations are spread across inode utility and other inode files.

## Integration Points
Creation, directory, unlink, quota, repair, and inode inactive paths include this header to initialize or tear down inode state. The creation flags interact with parent-pointer and xattr setup in `xfs_inode_init`.

## Risks
The declared `xfs_dic2xflags` prototype is not implemented in the listed C file, so its definition must live elsewhere or be conditionally absent in the broader project. Incorrect use of `XFS_ICREATE_UNLINKABLE` can skip attr-fork creation needed for parent pointers.

## Test and Build Signals
Build signals include all users resolving declared symbols and matching prototypes. Runtime coverage is indirect through inode creation, link/unlink operations, timestamp updates, and inode free paths.
