# Research: sources/linux/fs/nullfs.c

## Purpose
`nullfs.c` implements a minimal internal pseudo-filesystem that is permanently empty and immutable. It provides a single global, non-user-mountable superblock instance with an empty root directory.

## Important APIs/Data Structures
- `nullfs_super_operations` provides only `.statfs = simple_statfs`.
- `nullfs_fs_fill_super()` initializes the superblock fields and creates the immutable root inode.
- `nullfs_fs_get_tree()` uses `get_tree_single()` for a single global instance.
- `nullfs_fs_context_ops` exposes only `.get_tree`.
- `nullfs_init_fs_context()` marks the filesystem context global, `SB_NOUSER`, noexec, and nodev.
- `nullfs_fs_type` registers the filesystem type name `nullfs` and `kill_anon_super`.

## Control Flow
VFS initialization calls `nullfs_init_fs_context()`, which assigns context operations and flags. `get_tree_single()` then calls `nullfs_fs_fill_super()`. The fill function sets fixed superblock properties, allocates a new inode, converts it into an empty directory, initializes timestamps, assigns inode number 1, marks it immutable, and installs it as `s_root`.

## Dependencies
The file depends on kernel superblock type definitions, filesystem context APIs, and magic constants. It uses generic helpers including `simple_statfs`, `new_inode`, `make_empty_dir_inode`, `simple_inode_init_ts`, `d_make_root`, `get_tree_single`, and `kill_anon_super`.

## Integration Points
- Exposes `struct file_system_type nullfs_fs_type` for registration by code outside this file.
- Intended as a global kernel-internal filesystem because `SB_NOUSER` prevents ordinary userspace mounting.
- The immutable empty root means no inode, file, directory, xattr, or export operation tables are installed beyond statfs.

## Risks
- If `d_make_root()` fails, the function returns `-ENOMEM`; ownership of the inode follows the helper's usual semantics and should remain aligned with VFS expectations.
- The global single-instance design is explicitly noted as a current limitation if userspace mounting is added later.
- Because `s_export_op` and `s_xattr` are NULL, callers must not expect export or xattr support.

## Test/Build Signals
- Build should verify `NULL_FS_MAGIC` and filesystem context APIs are available.
- Runtime tests should verify the filesystem is not user mountable, has an empty immutable root, reports statfs through `simple_statfs`, and tears down through `kill_anon_super`.
