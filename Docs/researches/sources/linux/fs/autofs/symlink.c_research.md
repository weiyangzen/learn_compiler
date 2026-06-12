# Research: sources/linux/fs/autofs/symlink.c

## Purpose
This file supplies the inode operation used by autofs symlinks. It returns the link target stored in the inode private pointer and updates autofs last-used state for non-daemon access.

## Important APIs/Data Structures
The key function is `autofs_get_link`, exposed through `const struct inode_operations autofs_symlink_inode_operations`. It reads `struct autofs_sb_info`, `struct autofs_info`, `dentry->d_fsdata`, and `d_inode(dentry)->i_private`.

## Control Flow
VFS symlink resolution calls `.get_link`. RCU-only calls without a dentry return `-ECHILD` to force a non-RCU retry. For ordinary callers, the function fetches autofs private state, updates `ino->last_used` unless the caller is the daemon in oz mode, and returns the target string stored by `autofs_dir_symlink`.

## Dependencies
It depends on `autofs_i.h`, the autofs oz-mode test, VFS delayed-call link API conventions, and the symlink allocation path in `root.c` that stores a duplicated string in `inode->i_private`.

## Integration Points
`inode.c` assigns this operation to symlink inodes from `autofs_get_inode`. `root.c` creates symlink inodes and fills `i_private`, while `inode.c` frees that pointer during inode eviction.

## Risks
The function assumes `i_private` remains valid for the inode lifetime and that RCU symlink lookup is retried. Missing last-used updates would cause active symlink triggers to expire too aggressively; updating during daemon access would keep entries alive because of maintenance operations.

## Test/Build Signals
Build signals are resolution of `autofs_symlink_inode_operations` from inode creation. Runtime signals include successful symlink traversal, correct `-ECHILD` handling in RCU lookup, and expire timers refreshing only for non-daemon symlink use.
