# Research: sources/linux/fs/qnx6/Makefile

## Purpose
The QNX6 Makefile builds the read-only QNX6 filesystem module and applies debug compiler flags when requested.

## Important APIs/Data Structures
It defines `obj-$(CONFIG_QNX6FS_FS) += qnx6.o`, `qnx6-objs := inode.o dir.o namei.o super_mmi.o`, and `ccflags-$(CONFIG_QNX6FS_DEBUG) += -DDEBUG`.

## Control Flow
When `CONFIG_QNX6FS_FS` is enabled, the build links core mount/inode logic, directory iteration and lookup, and MMI superblock handling into `qnx6.o`. Debug builds define `DEBUG`, enabling `pr_debug()` output where compiled.

## Dependencies
The Makefile depends on `QNX6FS_FS` and `QNX6FS_DEBUG`. The source grouping reflects dependencies among `inode.c`, `dir.c`, `namei.c`, `super_mmi.c`, and `qnx6.h`.

## Integration Points
The produced object registers filesystem type `qnx6` from `inode.c`. MMI filesystem support is always linked into the qnx6 module and selected at mount time by option parsing.

## Risks
Leaving out `super_mmi.o` would break the `mmi_fs` mount option, and leaving out `dir.o` or `namei.o` would break directory operations installed by `qnx6_iget()`.

## Test/Build Signals
Successful module builds should produce `qnx6.ko`; debug builds should compile with `-DDEBUG` and no missing superblock debug symbols.
