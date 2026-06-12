# Research: sources/linux/fs/hugetlbfs/Makefile

## Purpose
This Kbuild file defines the hugetlbfs build unit and includes it in the kernel build when hugetlbfs support is configured.

## Important APIs/Data Structures
It maps `obj-$(CONFIG_HUGETLBFS)` to the composite object `hugetlbfs.o` and defines `hugetlbfs-objs := inode.o`.

## Control Flow
When `CONFIG_HUGETLBFS` is enabled, Kbuild compiles `inode.c` and links it into `hugetlbfs.o`. If hugetlbfs is built as a module, the same composite object becomes the module payload; if built in, it is linked into the kernel image.

## Dependencies
The file depends on the Kbuild object aggregation convention and the `CONFIG_HUGETLBFS` Kconfig symbol. All implementation symbols for hugetlbfs in this directory are expected to come from `inode.o`.

## Integration Points
This file connects the hugetlbfs Kconfig selection to `sources/linux/fs/hugetlbfs/inode.c`, whose `fs_initcall()` registers the filesystem and internal hugetlbfs mounts.

## Risks
Because the composite object has only one source object, removing or renaming `inode.o` would prevent hugetlbfs from linking at all. Adding future hugetlbfs implementation files without updating `hugetlbfs-objs` would produce unresolved symbols or dead code outside the build.

## Test/Build Signals
Build signals are successful compilation and linkage of `hugetlbfs.o` under `CONFIG_HUGETLBFS`. A disabled config should omit this directory's object from the final build.
