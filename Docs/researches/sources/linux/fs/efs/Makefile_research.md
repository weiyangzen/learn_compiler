# Research: sources/linux/fs/efs/Makefile

## Purpose
This Makefile defines the object aggregation for the Linux EFS filesystem implementation.

## Important APIs/Data Structures
It maps `obj-$(CONFIG_EFS_FS)` to `efs.o` and defines `efs-objs` as `super.o inode.o namei.o dir.o file.o symlink.o`.

## Control Flow
There is no runtime flow. Kbuild uses the `CONFIG_EFS_FS` symbol to decide whether to build and link the listed objects.

## Dependencies
The file depends on Kbuild conventions and the `EFS_FS` Kconfig symbol. The object list assumes common declarations from `efs.h`.

## Integration Points
It links together filesystem registration, inode reading and extent mapping, directory iteration, name lookup/export support, file block mapping, and symlink reads.

## Risks
Because EFS functionality is split across small files, omitting any object would produce missing symbols or a mounted filesystem with incomplete VFS operation tables.

## Test/Build Signals
Successful module or built-in builds should compile all six objects into `efs.o`. Link-time undefined references involving `efs_lookup`, `efs_iget`, `efs_symlink_aops`, or `efs_dir_operations` point to Makefile aggregation problems.
