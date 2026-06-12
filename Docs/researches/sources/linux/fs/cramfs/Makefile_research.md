# Research: sources/linux/fs/cramfs/Makefile

## Purpose
This Makefile defines how the CramFS filesystem object is built.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRAMFS) += cramfs.o` ties the object to the main Kconfig option.
- `cramfs-objs := inode.o uncompress.o` links VFS/filesystem code with zlib decompression wrappers.

## Control Flow
There is no runtime control flow. Kbuild combines `inode.o` and `uncompress.o` into `cramfs.o` when CramFS is enabled.

## Dependencies
It depends on `CONFIG_CRAMFS` and indirectly on `ZLIB_INFLATE`, which is selected by Kconfig.

## Integration Points
The object list defines the internal module boundary: `inode.c` owns VFS/mount/read logic, while `uncompress.c` owns the shared inflate stream.

## Risks
Adding new CramFS implementation files requires updating this Makefile. Since decompression is a separate object, missing linkage would fail filesystem reads even if mounting code builds.

## Test/Build Signals
Build CramFS built-in and as a module. Confirm the resulting object exports the filesystem registration and includes decompression symbols.
