# Research: sources/linux/fs/ufs/Makefile

## Purpose
`Makefile` defines how the Linux UFS filesystem object is built from its component source files and how debug compile flags are applied.

## Important APIs/Data Structures
- `obj-$(CONFIG_UFS_FS) += ufs.o` builds the UFS composite object when configured.
- `ufs-objs` lists object components: `balloc.o`, `cylinder.o`, `dir.o`, `file.o`, `ialloc.o`, `inode.o`, `namei.o`, `super.o`, and `util.o`.
- `ccflags-$(CONFIG_UFS_DEBUG) += -DDEBUG` enables debug logging at compile time.

## Control Flow
There is no runtime control flow. Kbuild aggregates the listed objects into `ufs.o` according to `CONFIG_UFS_FS`.

## Dependencies
This file depends on Kbuild variables and the UFS configuration symbols declared in `Kconfig`.

## Integration Points
The listed object order defines the compilation unit set for the UFS module. The source files in this work item are a subset of the `ufs-objs`; `namei.c`, `super.c`, and `util.c` are referenced here but are outside this work item.

## Risks
Omitting an object from `ufs-objs` would break linker resolution for cross-file APIs such as allocation, inode operations, directory operations, and superblock setup. Debug flag changes affect all UFS compilation units.

## Test/Build Signals
Primary signals are successful `CONFIG_UFS_FS=y` and `CONFIG_UFS_FS=m` builds, plus a debug build that verifies `-DDEBUG` reaches UFS source files.

