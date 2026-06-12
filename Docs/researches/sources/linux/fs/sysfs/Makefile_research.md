# Research: sources/linux/fs/sysfs/Makefile

## Purpose
The sysfs Makefile defines which implementation units are linked into the sysfs virtual filesystem.

## Important APIs/data structures
The key build variable is `obj-y`, set to `file.o dir.o symlink.o mount.o group.o`. These objects implement sysfs regular and binary files, directories, symlinks, mounting, and attribute groups.

## Control flow
When the sysfs directory is entered by kbuild, these objects are unconditionally built for that directory. The parent build logic decides whether the directory is included based on `CONFIG_SYSFS`.

## Dependencies
The listed objects depend on kernfs, kobject infrastructure, VFS mount APIs, and the internal `sysfs.h` header. The Makefile itself has no conditional object selection.

## Integration points
This file is the build integration point connecting the Kconfig symbol to the C implementation files in `fs/sysfs/`. Adding new sysfs implementation files would require updating this object list.

## Risks
Missing an object here causes link failures or absent sysfs functionality. The unconditional `obj-y` list assumes the parent directory only descends when sysfs is enabled.

## Test/build signals
Build success with `CONFIG_SYSFS=y` is the main signal. Link errors around exported sysfs symbols or missing mount/file/group helpers would point back to this object list.
