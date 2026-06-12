# Research: sources/linux/fs/jfs/Makefile

## Purpose
This Makefile defines how the JFS filesystem object is assembled from its component source files. It ties the `CONFIG_JFS_FS` and `CONFIG_JFS_POSIX_ACL` Kconfig symbols to actual object inclusion.

## Important APIs/Data Structures
The primary build target is `jfs.o`, added via `obj-$(CONFIG_JFS_FS) += jfs.o`. The `jfs-y` list contains core implementation objects such as `super.o`, `file.o`, `inode.o`, allocation map code, transaction/log managers, xattr, ioctl, discard, resize, and metadata helpers. `jfs-$(CONFIG_JFS_POSIX_ACL) += acl.o` conditionally includes POSIX ACL code.

## Control Flow
There is no runtime flow. Kbuild expands `jfs-y` into the linked contents of `jfs.o` when JFS is enabled. If ACL support is enabled, `acl.o` joins the same composite object.

## Dependencies
The file depends on Kbuild composite-object conventions and the Kconfig symbols defined in `Kconfig`. The listed object names imply dependencies between the VFS-facing files, metadata managers, transaction manager, log manager, xattr support, and block allocation map.

## Integration Points
This file is the build integration point for the JFS subsystem. The source files researched in this work item are represented here by `file.o`, `inode.o`, `jfs_debug.o`, `jfs_dmap.o`, `jfs_discard.o`, `ioctl.o`, and optionally `acl.o`.

## Risks
Adding a source file without updating this list would leave code unbuilt. Moving declarations behind config guards without matching object selection can cause unresolved symbols or dead declarations. ACL hooks in VFS operation tables must match conditional inclusion of `acl.o`.

## Test/Build Signals
Builds with `CONFIG_JFS_FS=y/m` should produce `jfs.o`. Builds with `CONFIG_JFS_POSIX_ACL=y` should include `acl.o`; disabled ACL builds should still link because `jfs_acl.h` provides stubs where needed.
