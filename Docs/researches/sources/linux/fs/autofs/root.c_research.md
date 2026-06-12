# Research: sources/linux/fs/autofs/root.c

## Purpose
This file implements autofs root and directory behavior: lookups, dentry automount management, daemon-only mutations, root ioctls, and the transition between active and expiring dentries.

## Important APIs/Data Structures
It defines `autofs_root_operations`, `autofs_dir_operations`, `autofs_dir_inode_operations`, `autofs_dentry_operations`, and exported `is_autofs_dentry`. Important helpers include `autofs_d_automount`, `autofs_d_manage`, `autofs_lookup`, `autofs_dir_mkdir`, `autofs_dir_symlink`, `autofs_dir_unlink`, `autofs_dir_rmdir`, and `autofs_root_ioctl_unlocked`.

## Control Flow
Path walks enter through `.d_manage` and `.d_automount`, which suppress daemon self-triggering, wait for pending expires, wait for pending mounts, and notify the daemon when a mount trigger needs service. Lookups create `autofs_info` records and active-list entries or revive active unhashed dentries. Daemon operations convert negative trigger dentries into persistent directories or symlinks, or drop them into the expiring list during unlink/rmdir. Root ioctls release waits, enter catatonic mode, report protocol versions, manage timeouts, ask umount state, and launch expiration.

## Dependencies
It depends on autofs private state, VFS dentry operations, managed dentry flags, capability checks, compat ioctls, `autofs_wait`, `autofs_expire_wait`, `autofs_expire_run`, and `autofs_expire_multi`.

## Integration Points
`inode.c` installs these operations on autofs root and directory inodes and as default dentry operations. `waitq.c` handles daemon communication requested here. `expire.c` supplies expire selection and wait behavior used by ioctl and path walk management.

## Risks
The main risks are stale unhashed dentries during expire/mount races, incorrect RCU-walk return behavior, daemon permission bypass, and managed flag maintenance for v4 pseudo-direct leaf mounts. The active and expiring lists must be updated under `lookup_lock` to avoid dentry lifetime bugs.

## Test/Build Signals
Useful runtime signals include non-daemon lookups triggering daemon waits, daemon mkdir/symlink creating persistent entries, `AUTOFS_IOC_READY` and `AUTOFS_IOC_FAIL` waking waiters, compat timeout ioctls working, and path walks returning `-ECHILD` only when RCU mode needs ref-walk retry.
