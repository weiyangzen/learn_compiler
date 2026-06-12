# Research: sources/linux/fs/nfs/Makefile

## Purpose
`fs/nfs/Makefile` maps NFS Kconfig symbols to object files for the core NFS client, protocol-version modules, optional features, and pNFS layout driver subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_NFS_FS) += nfs.o` builds the core module.
- `nfs-y` lists core files: client, directory/file/inode/super, I/O, direct, pagelist, read/write, namespace, mount client, tracing, export, sysfs, and fs_context.
- Conditional additions include root NFS, sysctl, FS-Cache, and localio.
- `nfsv2-y`, `nfsv3-y`, and `nfsv4-y` define version-specific composite objects.
- Subdir objects are selected by `CONFIG_PNFS_FILE_LAYOUT`, `CONFIG_PNFS_BLOCK`, and `CONFIG_PNFS_FLEXFILE_LAYOUT`.

## Control Flow
GNU/kbuild variable expansion selects object lists at compile time. The core `nfs.o` is built when `CONFIG_NFS_FS` is enabled. Version-specific composite objects are independently built according to their config symbols. NFSv4 conditionally adds legacy DNS, sysctl, v4.0, and v4.2 objects. Layout subdirectories are delegated to their own Makefiles.

## Dependencies
Depends on Kconfig symbols defined in `fs/nfs/Kconfig` and other kernel config, plus source files in the NFS tree. Trace objects add `-I$(src)` for local headers.

## Integration Points
This file is the build integration point between the Kconfig options and all NFS client source modules. It includes `blocklayout/` when `CONFIG_PNFS_BLOCK` is enabled, linking to the researched blocklayout driver files.

## Risks
Composite object lists must stay synchronized with source files and feature symbols. Optional additions such as `nfs-$(CONFIG_NFS_FSCACHE)` must match Kconfig selections or users can enable features without compiled support. Trace include flags are object-specific and can break if trace header locations change.

## Test/Build Signals
Build validation is via kbuild targets for combinations of `NFS_FS`, versions, `NFS_FSCACHE`, `NFS_LOCALIO`, and pNFS layouts. Missing object errors, undefined symbols, or absent subdirectory builds are the primary signals.
