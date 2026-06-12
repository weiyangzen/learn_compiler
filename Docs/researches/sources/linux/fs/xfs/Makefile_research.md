# Research: sources/linux/fs/xfs/Makefile

## Purpose
`fs/xfs/Makefile` composes the `xfs.o` kernel object from libxfs, high-level filesystem code, log/transaction recovery code, optional feature code, and online scrub/repair code. It also sets include paths required by trace events and shared libxfs headers.

## Important APIs/data structures
- `obj-$(CONFIG_XFS_FS) += xfs.o` is the top-level build hook.
- `ccflags-y` adds `$(src)` and `$(src)/libxfs` include paths.
- `xfs-y` begins with `xfs_trace.o`, then adds the shared `libxfs/` objects such as `xfs_ag.o`, `xfs_ag_resv.o`, `xfs_alloc.o`, and `xfs_alloc_btree.o`.
- Conditional object groups use `xfs-$(CONFIG_XFS_QUOTA)`, `xfs-$(CONFIG_XFS_RT)`, `xfs-$(CONFIG_XFS_POSIX_ACL)`, `xfs-$(CONFIG_XFS_ONLINE_SCRUB_STATS)`, and internal symbols such as `CONFIG_XFS_BTREE_IN_MEM`.
- Nested `ifeq ($(CONFIG_XFS_ONLINE_SCRUB),y)` and `ifeq ($(CONFIG_XFS_ONLINE_REPAIR),y)` sections gate large scrub/repair object sets.

## Control flow
The build starts with trace support because trace macros can expand heavily and are intentionally compiled first. The Makefile then orders libxfs code before high-level XFS code, adds log and intent recovery objects, and finally appends optional features. If online scrub is enabled, scrub objects are compiled; if repair is also enabled, additional repair-specific objects are appended inside the scrub block.

## Dependencies
The file depends on Kconfig symbols defined in `fs/xfs/Kconfig` and global kernel symbols such as `CONFIG_SYSCTL`, `CONFIG_COMPAT`, `CONFIG_EXPORTFS_BLOCK_OPS`, `CONFIG_MEMORY_FAILURE`, and `CONFIG_FS_DAX`. It assumes source files in `fs/xfs/`, `fs/xfs/libxfs/`, and `fs/xfs/scrub/` are present and have compatible internal headers.

## Integration points
This is the integration map for XFS compilation. The listed group files are directly wired here: `libxfs/xfs_ag.o`, `libxfs/xfs_ag_resv.o`, `libxfs/xfs_alloc.o`, and `libxfs/xfs_alloc_btree.o` are always built when `CONFIG_XFS_FS` is enabled. `xfs_xattr.o` is part of high-level code and integrates XFS with the generic VFS xattr layer from `fs/xattr.c`.

## Risks
Object ordering matters for trace definitions and for shared libxfs assumptions. Mis-gating optional files can produce unresolved symbols when feature code is compiled without its helpers, or dead code paths when a Kconfig feature is enabled but object files are omitted. The online scrub/repair blocks are large, so feature additions need careful placement to avoid building repair without scrub prerequisites.

## Test/build signals
The primary signal is successful kernel compilation across representative configs: base XFS, module build, quota, ACL, realtime, DAX notification, scrub, scrub stats, repair, compat ioctl, sysctl, and debug. Link errors are especially useful here because this file is the final object inclusion contract for symbols implemented across XFS subsystems.
