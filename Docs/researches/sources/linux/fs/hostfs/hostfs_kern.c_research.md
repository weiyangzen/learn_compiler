# Research: sources/linux/fs/hostfs/hostfs_kern.c

## Purpose
This file implements the kernel/VFS side of UML hostfs, mapping guest filesystem operations onto host paths under a configured root.

## Important APIs and Data Structures
`struct hostfs_fs_info` stores the host root path. `struct hostfs_inode_info` stores the host file descriptor, opened mode, VFS inode, open mutex, host device identity, and birth time. Major operation tables include `hostfs_sbops`, `hostfs_file_fops`, `hostfs_dir_fops`, `hostfs_aops`, `hostfs_iops`, `hostfs_dir_iops`, `hostfs_link_iops`, and `hostfs_context_ops`.

## Control Flow
Mount setup allocates fs context state, parses root options, and fills a nodev superblock by statting the host root and creating the root inode. Path helpers combine dentry paths with the configured host root. Lookup and create call host stat/create wrappers and instantiate inodes. File I/O uses page-cache operations that call host `pread64`/`pwrite64` wrappers. Directory iteration opens a host directory, seeks to `ctx->pos`, emits entries, and closes it. Metadata and namespace operations call the corresponding host helper wrappers.

## Dependencies
The file depends on Linux VFS, page cache, fs_context parsing, superblock and inode APIs, UML setup hooks, and the helper ABI declared in `hostfs.h` and implemented by `hostfs_user.c`.

## Integration Points
It registers the `hostfs` filesystem type and exposes the guest-facing VFS behavior. It integrates with `hostfs_user.c` for every host operation and with `hostfs_user_exp.c` when those helpers are exported in the UML build.

## Risks
Path construction relies on raw dentry paths and prefix replacement; root confinement depends on this logic and the configured `root_ino`. A single cached host fd is widened from read to write modes under `open_mutex`, so fd replacement must be race-safe. Append mode blocks unlink/truncate behavior but also changes how host files are opened.

## Test and Build Signals
Build coverage requires UML and `CONFIG_HOSTFS`. Runtime signals include mounting with and without a root argument, reading/writing/mmaping files, directory iteration with stable offsets, chmod/chown/truncate/timestamp changes, symlink resolution, rename flags, fsync, and statfs propagation.
