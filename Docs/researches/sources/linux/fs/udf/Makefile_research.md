# Research: sources/linux/fs/udf/Makefile

## Purpose
The UDF Makefile defines the object composition for the Linux UDF filesystem. It connects the `CONFIG_UDF_FS` Kconfig symbol to the `udf.o` composite object and lists the implementation files that make up the filesystem.

## Important APIs/Data Structures
- `obj-$(CONFIG_UDF_FS) += udf.o`: builds UDF only when configured.
- `udf-objs`: aggregates allocation, directory, file, inode, low-level, name lookup, partition, superblock, truncate, symlink, metadata, time, and unicode objects.

## Control Flow
There is no runtime control flow. Kbuild expands `udf-objs` into compilation units, links them into `udf.o`, and either links that into vmlinux or packages it as a module depending on `CONFIG_UDF_FS`.

## Dependencies
The Makefile depends on the Kbuild composite-object mechanism and the `CONFIG_UDF_FS` symbol from `Kconfig`. Several objects listed here are outside this work item, but this file is the local integration point that proves the listed sources are part of the UDF build.

## Integration Points
- Files in this work item that are directly listed: `balloc.o`, `dir.o`, `file.o`, `ialloc.o`, `inode.o`, `lowlevel.o`, and `directory.o`.
- Other listed objects provide name lookup, partition mapping, superblock mount, truncation, symlink, time, unicode, and miscellaneous helpers consumed by the work-item files.

## Risks
- Removing an object from `udf-objs` can produce unresolved symbols or missing runtime functionality.
- Reordering normally should not matter for Kbuild, but duplicate or stale names will break the build.
- Adding a source file without updating this list leaves it uncompiled.

## Test/Build Signals
- `CONFIG_UDF_FS=m` should link a complete `udf.ko`.
- `CONFIG_UDF_FS=y` should link all listed objects into the kernel without unresolved UDF symbols.
