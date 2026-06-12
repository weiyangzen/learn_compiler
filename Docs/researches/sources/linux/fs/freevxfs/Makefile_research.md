# Research: sources/linux/fs/freevxfs/Makefile

## Purpose
This Makefile defines how the FreeVxFS driver is built when `CONFIG_VXFS_FS` is enabled.

## Important APIs/Data Structures
The build target is `freevxfs.o`. Its object list is `vxfs_bmap.o`, `vxfs_fshead.o`, `vxfs_immed.o`, `vxfs_inode.o`, `vxfs_lookup.o`, `vxfs_olt.o`, `vxfs_subr.o`, and `vxfs_super.o`.

## Control Flow
There is no runtime control flow. Kbuild includes `freevxfs.o` when `obj-$(CONFIG_VXFS_FS)` expands to `obj-y` or `obj-m`.

## Dependencies
The Makefile depends on the `VXFS_FS` Kconfig symbol and on all listed C translation units compiling as one logical driver.

## Integration Points
The final linked object provides the module initialized by `vxfs_super.c`, including filesystem registration and cache setup. Header-only files are pulled in through C includes rather than listed here.

## Risks
Adding a new implementation file without updating `freevxfs-objs` would silently omit it from the driver. Conversely, removing a listed file would break the build.

## Test/Build Signals
Build success of `freevxfs.o` confirms all listed objects compile and link together. For module builds, the resulting module name is `freevxfs`.
