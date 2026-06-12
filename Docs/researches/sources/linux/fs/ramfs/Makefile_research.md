# Research: sources/linux/fs/ramfs/Makefile

## Purpose
This Makefile builds the ramfs filesystem objects and selects the MMU or no-MMU file operation implementation.

## Important APIs/data structures
The important build variables are `obj-y`, `ramfs-objs`, and `file-mmu-y`. `obj-y += ramfs.o` links ramfs into the filesystem build, while `ramfs-objs` composes `ramfs.o` from `inode.o` and the selected file implementation.

## Control flow
The build always starts with `file-mmu-y := file-nommu.o`, then overrides it with `file-mmu.o` when `CONFIG_MMU` is enabled. `ramfs-objs += inode.o $(file-mmu-y)` selects exactly one file operations object for the target configuration.

## Dependencies
It depends on Kbuild object aggregation and `CONFIG_MMU`. The selected object must define `ramfs_file_operations` and `ramfs_file_inode_operations`, which are referenced from `inode.c` through `internal.h`.

## Integration points
`inode.c` provides mount and inode creation logic; `file-mmu.c` provides normal MMU file operations; `file-nommu.c` provides direct-mapping-aware no-MMU operations. This Makefile binds those pieces into one `ramfs.o`.

## Risks
A build-rule regression can link both file implementations or neither, causing duplicate or missing symbol errors. The variable name `file-mmu-y` is configuration-sensitive and must remain consistent with Kbuild expansion.

## Test/build signals
Build ramfs with `CONFIG_MMU=y` and `CONFIG_MMU=n` to confirm the selected object. Symbol resolution for `ramfs_file_operations` and `ramfs_file_inode_operations` is the key build signal.
