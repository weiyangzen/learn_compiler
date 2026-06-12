# Research: sources/linux/arch/s390/hypfs/inode.c

## Purpose
Provides the core `s390_hypfs` filesystem implementation: superblock setup, inode creation, read/write file operations, update throttling, and tree regeneration. It is the integration point that dispatches to either z/VM or LPAR-specific population code.

## Important APIs/Data Structures
- `struct hypfs_sb_info`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct dentry`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct mutex`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct inode`: named data layout or tagged type defined here and consumed by other s390 code.
- `simple_inode_init_ts()`: visible helper or internal step that shapes how callers use this file.
- `simple_recursive_removal()`: visible helper or internal step that shapes how callers use this file.
- `set_nlink()`: visible helper or internal step that shapes how callers use this file.
- `clear_inode()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
Mount setup flows through `hypfs_init_fs_context()`, option parsing, and `hypfs_fill_super()`, which creates the root inode and dispatches to either `hypfs_vm_create_files()` or `hypfs_diag_create_files()` before adding the persistent `update` control file. Regular file reads duplicate the backing string into `file->private_data` at open time and serve it via `hypfs_read_iter()`. Writes to `update` are serialized by `hypfs_sb_info.lock`, rate-limited to one rebuild per second, and cause the transient subtree list to be removed and regenerated. Unmount tears down the tree with `kill_anon_super()` plus private-state cleanup.

## Dependencies
- Direct includes: `<linux/types.h>`, `<linux/errno.h>`, `<linux/fs.h>`, `<linux/fs_context.h>`, `<linux/fs_parser.h>`, `<linux/namei.h>`, `<linux/vfs.h>`, `<linux/slab.h>`.
- The implementation also depends on the unlisted local hypfs support layer (`hypfs.h` and, for DIAG 204 paths, `hypfs_diag.h`) for directory creation, dbfs registration, and machine-specific dispatch.

## Integration Points
This file plugs into the `s390_hypfs` mount/update flow. Depending on the file, it either registers a dbfs-backed binary snapshot, contributes tree-population helpers called from `inode.c`, or defines the shared layout used across those layers.

## Risks
- Update writes rebuild the whole tree, so expensive hypervisor calls and concurrent readers must be coordinated carefully.
- The one-update-per-second throttle intentionally trades freshness for consistency and cost control; callers cannot bypass it.
- File contents are copied at open time, which avoids mutation during reads but can diverge from the live tree until the next open.

## Test/Build Signals
There are no local tests in the file. Practical validation is mount/unmount of `s390_hypfs`, reading generated attribute files, writing the `update` control file, and checking that one-second throttling plus machine-type dispatch (`machine_is_vm()` vs LPAR) behave correctly. Build-time signal comes from successful registration of the filesystem type and mount point.
