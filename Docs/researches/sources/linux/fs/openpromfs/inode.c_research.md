# Research: sources/linux/fs/openpromfs/inode.c

## Purpose
This file implements the `openpromfs` filesystem, exposing OpenPROM device-tree nodes as directories and OpenPROM properties as readable files. It provides inode allocation, lookup, directory iteration, property formatting, superblock setup, filesystem registration, and module lifecycle.

## Important APIs and Data Structures
Key structures are `struct op_inode_info`, `enum op_inode_type`, and `union op_inode_data`, which attach either a `struct device_node *` or `struct property *` to a VFS inode. Important functions include `openpromfs_lookup()`, `openpromfs_readdir()`, `property_open()`, `property_show()`, `openprom_alloc_inode()`, `openprom_free_inode()`, `openprom_fill_super()`, `openpromfs_get_tree()`, `openpromfs_init_fs_context()`, `init_openprom_fs()`, and `exit_openprom_fs()`. The main operation tables are `openpromfs_prop_ops`, `openprom_operations`, `openprom_inode_operations`, `openprom_sops`, and `openpromfs_context_ops`.

## Control Flow
Module initialization creates `op_inode_cache`, then registers the `openpromfs` filesystem. Mounting uses `get_tree_single()` and `openprom_fill_super()`, which creates the root inode for `/` using `of_find_node_by_path("/")`, assigns directory inode/file operations, and installs the root dentry. Lookup locks `op_mutex`, searches child device nodes by basename first and properties second, obtains or initializes an inode by the OpenPROM unique id, assigns directory or regular-file operations, and returns `d_splice_alias()`. Directory iteration emits `.` and `..`, then child nodes as directories followed by properties as regular files. Property reads use seq_file and format values as printable strings, byte hex, or 32-bit hex words.

## Dependencies
The file depends on OpenPROM and Open Firmware device-tree structures from `asm/openprom.h`, `asm/oplib.h`, and `asm/prom.h`, generic VFS and fs-context APIs, seq_file, slab caches, simple statfs, and `OPENPROM_SUPER_MAGIC`.

## Integration Points
It registers a filesystem named `openpromfs` with alias `openpromfs`. VFS lookup and readdir paths expose firmware nodes and properties to userspace. The inode cache integrates with superblock inode allocation via `s_op->alloc_inode` and `s_op->free_inode`.

## Risks
The filesystem holds raw pointers to firmware nodes and properties, so it assumes the OpenPROM tree lifetime is stable while mounted. `op_mutex` serializes tree traversal but does not by itself validate external lifetime changes. Property display casts data to `unsigned int *` for aligned 32-bit rendering, which relies on property storage suitability. The special `security-password` property under `options` is mode-restricted, so permission regressions there would expose sensitive firmware data.

## Test and Build Signals
Build requires the architecture OpenPROM headers and `CONFIG_SUN_OPENPROMFS`. Runtime signals include successful mount, correct root directory creation, stable lookup/readdir output, readable property files with expected formatting, restricted mode for `options/security-password`, and clean unregister/cache destruction on module unload after `rcu_barrier()`.
