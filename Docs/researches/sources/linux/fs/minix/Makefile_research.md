# Research: sources/linux/fs/minix/Makefile

## Purpose
The MINIX `Makefile` maps `CONFIG_MINIX_FS` to the filesystem object and lists the constituent object files that form the `minix` built-in object or module.

## Important APIs and Data Structures
The key build variables are `obj-$(CONFIG_MINIX_FS) += minix.o` and `minix-objs := bitmap.o itree_v1.o itree_v2.o namei.o inode.o file.o dir.o`. These are kbuild variables, not C APIs.

## Control Flow
There is no runtime control flow. During kbuild, if `CONFIG_MINIX_FS=y`, `minix.o` is linked into the built-in kernel object set. If `CONFIG_MINIX_FS=m`, the same composite object becomes the `minix` module. If disabled, none of the listed objects are compiled for the filesystem.

## Dependencies
This file depends on the kbuild system and on `CONFIG_MINIX_FS` from `Kconfig`. The listed source objects depend on buffer-head, VFS, inode, directory, and MINIX-specific headers.

## Integration Points
The Makefile integrates all MINIX implementation units: bitmap allocation, V1/V2 inode trees, name lookup, inode/superblock logic, regular-file operations, and directory operations. It is the build counterpart to the user-facing Kconfig option.

## Risks
Omitting an object from `minix-objs` would create unresolved symbols or missing runtime functionality. Adding objects out of sync with Kconfig dependencies can break modular builds. Since `minix.o` is composite, duplicate global symbols across constituent files would surface at this link step.

## Test and Build Signals
Build signals are successful `CONFIG_MINIX_FS=y` and `CONFIG_MINIX_FS=m` builds, with `bitmap.o`, `file.o`, and `dir.o` included alongside inode/namei/tree objects. A module build should produce a single `minix.ko` containing all listed object code.
