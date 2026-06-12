# Research: sources/linux/include/linux/ramfs.h

## Purpose
This header declares the core ramfs filesystem helpers and exported operation tables used to mount and operate the in-memory filesystem.

## Important APIs/data structures
`ramfs_get_inode()` allocates or initializes an inode for a ramfs superblock. `ramfs_init_fs_context()` prepares mount context parsing. `ramfs_kill_sb()` tears down the superblock. `ramfs_nommu_expand_for_mapping()` is a no-op under `CONFIG_MMU` and an external helper without MMU support. The header also declares `ramfs_fs_parameters`, `ramfs_file_operations`, and `generic_file_vm_ops`.

## Control flow
Mounting initializes an fs context, creates a superblock, and uses `ramfs_get_inode()` for root and new inodes. File operations dispatch through the exported operation table. On unmount, `ramfs_kill_sb()` releases the superblock. NOMMU mapping may need explicit expansion before mapping file content.

## Dependencies
It includes `linux/fs_parser.h` and relies on VFS types including `super_block`, `inode`, `fs_context`, `file_operations`, `vm_operations_struct`, `umode_t`, and `dev_t`.

## Integration points
The header connects ramfs to the VFS mount API, fs parameter parsing, inode creation, file operations, and memory mapping support. It also shares generic file VM operations with other simple in-memory filesystems.

## Risks
Under MMU builds, mapping expansion always succeeds by definition, but NOMMU builds require real allocation behavior. Since ramfs has no backing store and no inherent size limit in this header, callers and mount policy must account for memory consumption.

## Test/build signals
Build signals include MMU and NOMMU configurations. Runtime signals include mounting ramfs, creating files/directories/devices, mmap behavior, parameter parsing, and clean unmount without leaked inodes or memory.
