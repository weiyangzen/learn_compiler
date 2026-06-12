# Research: sources/linux/fs/nfs/filelayout/Makefile

## Purpose
This Makefile builds the pNFS NFSv4.1 files layout driver module when `CONFIG_PNFS_FILE_LAYOUT` is enabled.

## Important APIs and Data Structures
The build target is `nfs_layout_nfsv41_files.o`. It is assembled from `filelayout.o` and `filelayoutdev.o`, which together provide the layout driver registration, file layout I/O operations, deviceid decoding, data-server selection, and commit routing.

## Control Flow
Kbuild includes this object only through `obj-$(CONFIG_PNFS_FILE_LAYOUT)`. When the configuration option is built-in, the object is linked into the kernel; when it is modular, it is built as a module. The `nfs_layout_nfsv41_files-y` line defines the constituent objects in deterministic link order.

## Dependencies
The Makefile depends on the kernel Kbuild system and on `CONFIG_PNFS_FILE_LAYOUT`. Its source dependencies are `filelayout.c`, `filelayoutdev.c`, and their shared header `filelayout.h`.

## Integration Points
The produced object exposes module metadata and `MODULE_ALIAS("nfs-layouttype4-1")` from `filelayout.c`, allowing the NFS pNFS core to load/register the files layout driver for NFSv4.1 file layouts.

## Risks
If either object is omitted, the driver would be incomplete: `filelayout.c` needs device helpers from `filelayoutdev.c`, and device decoding alone cannot register the layout driver. Configuration drift with pNFS core symbols would appear as link failures.

## Test and Build Signals
The key signal is a successful kernel build with `CONFIG_PNFS_FILE_LAYOUT=y` and `=m`. Module builds should produce `nfs_layout_nfsv41_files.ko` with both source objects linked and the expected layout alias.
