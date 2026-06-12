# Research: sources/linux/fs/configfs/Makefile

## Purpose
This Makefile declares how the configfs filesystem is built.

## Important APIs/Data Structures
- `obj-$(CONFIG_CONFIGFS_FS) += configfs.o` ties the object to the Kconfig symbol.
- `configfs-objs` lists the implementation units: `inode.o`, `file.o`, `dir.o`, `symlink.o`, `mount.o`, and `item.o`.

## Control Flow
There is no runtime control flow. Kbuild combines the listed objects into `configfs.o` when `CONFIG_CONFIGFS_FS` is enabled.

## Dependencies
It depends on the Kbuild configuration value from `Kconfig` and on all listed source files compiling together as one configfs module or built-in object.

## Integration Points
The object list shows the internal module boundary: mount registration, directory operations, file attributes, symlinks, inode handling, and item reference helpers are all linked into one configfs unit.

## Risks
Adding new configfs code without updating `configfs-objs` would leave symbols undefined or functionality absent. Object ordering is simple here, but all exported symbols must remain available to external client modules.

## Test/Build Signals
Build with `CONFIG_CONFIGFS_FS=y` and `m`; verify `configfs.o` includes all listed units and module loading exposes the configfs filesystem type.
