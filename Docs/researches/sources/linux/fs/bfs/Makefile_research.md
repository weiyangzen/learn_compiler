# Research: sources/linux/fs/bfs/Makefile

## Purpose
This file defines how the BFS filesystem driver is built.

## Important APIs/Data Structures
It maps `obj-$(CONFIG_BFS_FS)` to `bfs.o` and composes `bfs.o` from `inode.o`, `file.o`, and `dir.o`.

## Control Flow
The Kbuild system includes the composite object only when `CONFIG_BFS_FS` is enabled. Runtime behavior is provided by the listed source files.

## Dependencies
It depends on `CONFIG_BFS_FS` from Kconfig and on Kbuild composite-object conventions.

## Integration Points
`inode.o` supplies module init/exit and superblock operations, while `file.o` and `dir.o` supply VFS operation tables referenced from inode setup.

## Risks
Leaving out any listed object would break symbol resolution for file, directory, or superblock operations. The file intentionally keeps the driver small and tightly coupled.

## Test/Build Signals
Build signals are successful generation of `bfs.o` and no unresolved `bfs_*` operation symbols.
