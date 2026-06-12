# Research: sources/linux/fs/fsopen.c

## Purpose
`fsopen.c` implements the file-descriptor-based mount API syscalls `fsopen(2)`, `fspick(2)`, and `fsconfig(2)`. It exposes a filesystem context as an anonymous inode file, lets userspace stream configuration messages and read log output, then creates or reconfigures a superblock.

## Important APIs and Data Structures
The file defines `fscontext_fops` with `.read` and `.release`, plus syscall handlers `fsopen`, `fspick`, and `fsconfig`. Core data structures are `struct fs_context`, `struct fs_parameter`, and the context log `struct fc_log`. Internal helpers include `fscontext_create_fd()`, `fscontext_alloc_log()`, `vfs_cmd_create()`, `vfs_cmd_reconfigure()`, and `vfs_fsconfig_locked()`.

## Control Flow
`fsopen()` checks mount permission, resolves a filesystem type by name, creates a mount context, allocates a log, sets phase `FS_CONTEXT_CREATE_PARAMS`, and returns an anonymous fd. `fspick()` looks up an existing mount root and creates a reconfiguration context with phase `FS_CONTEXT_RECONF_PARAMS`. `fsconfig()` validates its command-specific arguments, converts user pointers into a typed `struct fs_parameter`, locks `fc->uapi_mutex`, and either parses a parameter or executes create/reconfigure commands. Successful create calls `vfs_get_tree()`, applies LSM mount checks, releases `s_umount`, and moves the context to `FS_CONTEXT_AWAITING_MOUNT`.

## Dependencies
This file depends on `fs_context` internals, anon inodes, VFS lookup, mount capability checks, LSM hooks, user-copy helpers, fd/file APIs, and UAPI mount command constants.

## Integration Points
Filesystem-specific parsers are reached through `vfs_parse_fs_param()`. Superblock creation goes through `vfs_get_tree()`, and reconfiguration goes through `reconfigure_super()`. Userspace tools interact through the returned fd, `read()` for log records, and `fsconfig()` commands.

## Risks
Context phase checks are the main safety boundary; accepting commands in the wrong phase could reconfigure or create at invalid times. Ownership transfer of parameter strings, blobs, paths, and files depends on callees clearing stolen pointers. `fspick()` requires the target dentry to be the mount root, avoiding partial-tree reconfiguration.

## Test/Build Signals
Signals include syscall argument validation tests, mount API integration tests, LSM mount-denial paths, log read behavior (`-ENODATA`, `-EMSGSIZE`), and create/reconfigure state-transition coverage.
