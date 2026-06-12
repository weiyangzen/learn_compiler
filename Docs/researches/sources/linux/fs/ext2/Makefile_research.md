# Research: sources/linux/fs/ext2/Makefile

## Purpose
This Makefile defines how the ext2 filesystem driver is built, including the base object list and optional feature objects for xattrs, ACLs, and security labels.

## Important APIs/Data Structures
- `obj-$(CONFIG_EXT2_FS) += ext2.o` conditionally builds the ext2 composite object.
- `ext2-y` lists the base objects: allocation, directories, regular files, inode allocation, inode mapping/writeback, ioctls, pathname operations, superblock, symlinks, and tracing.
- `CFLAGS_trace.o := -I$(src)` ensures tracepoint infrastructure can include ext2's local `trace.h`.
- `ext2-$(CONFIG_EXT2_FS_XATTR)`, `ext2-$(CONFIG_EXT2_FS_POSIX_ACL)`, and `ext2-$(CONFIG_EXT2_FS_SECURITY)` add optional objects.

## Control Flow
There is no runtime control flow. Kbuild expands the configuration-dependent object lists and links them into `ext2.o`.

## Dependencies
This file depends on Kconfig symbols from `fs/ext2/Kconfig`. Optional ACL and security objects depend on xattr support, as expressed in Kconfig and reflected by conditional object inclusion here.

## Integration Points
The Makefile ties the source files in this subset to the full ext2 driver. In this work item, `balloc.o`, `dir.o`, `file.o`, `ialloc.o`, `inode.o`, `ioctl.o`, `namei.o`, and optional `acl.o` are represented directly. `super.o`, `symlink.o`, `trace.o`, and xattr/security objects are referenced but outside the requested source subset.

## Risks
Adding code without updating these object lists can leave it unbuilt. Changing optional object conditions can make feature symbols available without implementation or include feature code when prerequisites are disabled.

## Test/Build Signals
- Base ext2 builds should compile every object in `ext2-y`.
- `CONFIG_EXT2_FS_POSIX_ACL=y` should add `acl.o`.
- `CONFIG_EXT2_FS_XATTR=y` should add all listed xattr objects.
- Trace builds should verify that `trace.o` can include the local trace header with the supplied include path.
