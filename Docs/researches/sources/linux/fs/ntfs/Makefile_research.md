# Research: sources/linux/fs/ntfs/Makefile

## Purpose
The NTFS Makefile defines the object composition for the legacy NTFS filesystem driver and debug compiler flag behavior.

## Important APIs/Data Structures
It builds `ntfs.o` from a long `ntfs-y` object list including `aops.o`, attribute, directory, inode, runlist, superblock, compression, iomap, debug, quota, object id, and block-device I/O components. It adds `-DDEBUG` when `CONFIG_NTFS_DEBUG` is enabled.

## Control Flow
There is no runtime flow. Kbuild includes `ntfs.o` when `CONFIG_NTFS_FS` is enabled and composes it from the listed object files.

## Dependencies
It depends on `CONFIG_NTFS_FS` and `CONFIG_NTFS_DEBUG` from Kconfig and on all listed NTFS source files being present and symbol-compatible.

## Integration Points
`aops.o` from this work item is one component of the linked NTFS driver. The Kconfig file selects iomap support, which several listed objects, including `aops.o` and `iomap.o`, require.

## Risks
Removing or renaming any object can break driver linkage. Debug flag changes alter compiled code paths across the whole NTFS driver. The large monolithic object list means cross-file symbol dependencies are resolved only when the whole driver is built.

## Test/Build Signals
Successful `ntfs.o` linkage is the main build signal. Debug builds should show `-DDEBUG` in compile flags. Runtime smoke tests include module load or built-in mount, file read/writeback paths, compressed reads, and sysctl/debug controls where configured.
