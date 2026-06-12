# Research: sources/linux/fs/hpfs/Makefile

## Purpose
This Makefile defines the HPFS composite object and its source-object composition.

## Important APIs and Data Structures
`obj-$(CONFIG_HPFS_FS) += hpfs.o` selects the filesystem composite object. `hpfs-objs` lists implementation objects: allocation, anode, buffer, dentry, directory, dnode, extended attributes, file, inode, map, name, namei, and superblock support.

## Control Flow
Kbuild includes `hpfs.o` only when `CONFIG_HPFS_FS` is enabled. It links the listed objects into that composite in order, providing all operation tables and helper functions required by the registered HPFS filesystem.

## Dependencies
The build depends on `CONFIG_HPFS_FS`, Kbuild composite-object conventions, and the internal declarations shared through `hpfs_fn.h`.

## Integration Points
The Makefile ties together the files covered in this work item with `super.c`, which is not in the requested list but supplies mount, superblock, ioctl, and error helpers referenced by the listed files.

## Risks
Omitting an object would break internal references such as directory operations calling dnode helpers or file operations calling anode allocation mapping. Adding unrelated objects here would change the filesystem build surface beyond this module.

## Test and Build Signals
Build signals are successful built-in and module builds for `CONFIG_HPFS_FS`. Runtime smoke coverage is mounting an HPFS image and exercising lookup, file I/O, directory mutation, and EA-backed metadata paths supplied by the composite.
