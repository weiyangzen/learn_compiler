# Research: sources/linux/fs/overlayfs/Makefile

## Purpose

This Makefile wires overlayfs into the kernel build. It builds the composite `overlay.o` object when `CONFIG_OVERLAY_FS` is enabled and lists the source objects that form the overlayfs implementation.

## Important APIs/Data Structures

- `obj-$(CONFIG_OVERLAY_FS) += overlay.o` makes overlayfs conditional on the Kconfig option.
- `overlay-objs` lists component objects: `super.o`, `namei.o`, `util.o`, `inode.o`, `file.o`, `dir.o`, `readdir.o`, `copy_up.o`, `export.o`, `params.o`, and `xattrs.o`.

## Control Flow

There is no runtime control flow. Build flow is controlled by Kbuild: if `CONFIG_OVERLAY_FS` is built-in or modular, Kbuild links the listed object files into `overlay.o`.

## Dependencies

The Makefile depends on Kbuild conventions and the `CONFIG_OVERLAY_FS` symbol defined in the overlayfs Kconfig file. The listed object files must provide the symbols needed across the overlayfs implementation.

## Integration Points

The files in this work item are part of the `overlay-objs` list: `inode.o`, `file.o`, `dir.o`, `copy_up.o`, and `export.o`. The Makefile also shows that these files integrate with superblock, lookup/namei, utility, readdir, parameter, and xattr support files.

## Risks

Removing a needed object from `overlay-objs` would cause link failures or missing runtime functionality. Adding objects out of dependency order is usually safe for linking, but missing Kconfig gating can build overlayfs unexpectedly or omit it when configured.

## Test/Build Signals

Build signals are direct: `CONFIG_OVERLAY_FS=y` should link overlayfs into the kernel, and `CONFIG_OVERLAY_FS=m` should build the overlay module. Link errors from symbols referenced by the listed implementation files indicate an incomplete object list or mismatched configuration.
