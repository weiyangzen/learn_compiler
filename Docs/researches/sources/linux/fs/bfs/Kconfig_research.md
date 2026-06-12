# Research: sources/linux/fs/bfs/Kconfig

## Purpose
This file defines the kernel configuration option for SCO UnixWare Boot File System support.

## Important APIs/Data Structures
The option is `CONFIG_BFS_FS`, a tristate depending on `BLOCK` and selecting `BUFFER_HEAD`. Help text documents the `/stand` UnixWare boot slice use case and module name `bfs`.

## Control Flow
Kconfig controls whether the BFS driver is disabled, built in, or built as a module. There is no runtime control flow in this file.

## Dependencies
It depends on block device support and selects buffer-head infrastructure because the BFS implementation reads and writes fixed-size disk blocks through buffer heads.

## Integration Points
`Makefile` uses `CONFIG_BFS_FS` to include `bfs.o`. `inode.c` supplies the module registration and filesystem type that become available when this option is enabled.

## Risks
Help text warns that root filesystems cannot be modules, though BFS is generally a UnixWare boot slice. Users must also have partition/slice support for practical mounting.

## Test/Build Signals
Build signals are `CONFIG_BFS_FS=m/y` producing the BFS driver and selecting needed buffer-head support. Runtime signals are module load and mounting a BFS volume.
