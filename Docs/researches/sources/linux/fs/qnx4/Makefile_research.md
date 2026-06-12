# Research: sources/linux/fs/qnx4/Makefile

## Purpose
The QNX4 Makefile builds the read-only QNX4 filesystem object from its implementation files.

## Important APIs/Data Structures
It defines `obj-$(CONFIG_QNX4FS_FS) += qnx4.o` and `qnx4-objs := inode.o dir.o namei.o bitmap.o`.

## Control Flow
When `CONFIG_QNX4FS_FS` is enabled, the build links superblock/inode handling, directory iteration, name lookup, and bitmap statfs support into `qnx4.o`.

## Dependencies
The Makefile depends on the `QNX4FS_FS` Kconfig symbol. Source dependencies are reflected in object grouping: `inode.o` provides registration and `qnx4_iget()`, `dir.o` uses lookup operations, `namei.o` uses inode loading, and `bitmap.o` supports free-block counting.

## Integration Points
The linked object exports a filesystem type named `qnx4` from `inode.c`. The module name documented by Kconfig is therefore matched by build output.

## Risks
Leaving out any listed object would break visible behavior: no directory iteration without `dir.o`, no lookup without `namei.o`, no free block count without `bitmap.o`, or no registration without `inode.o`.

## Test/Build Signals
Successful build under `CONFIG_QNX4FS_FS=m` should produce `qnx4.ko`; built-in mode should link all four objects without missing `qnx4_*` symbols.
