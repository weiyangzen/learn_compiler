# Research: sources/linux/fs/proc/self.c

## Purpose
Creates and resolves the persistent `/proc/self` symlink to the caller's thread-group ID within the proc mount's PID namespace.

## Important APIs/data structures
`proc_self_get_link()` computes the symlink target. `proc_self_inode_operations` provides `.get_link`. `self_inum` stores the allocated inode number. `proc_setup_self()` installs the persistent dentry, and `proc_self_init()` allocates its inode number.

## Control flow
During proc superblock setup, `proc_setup_self()` allocates a `self` dentry and symlink inode, assigns the preallocated inode number, root ownership, and symlink mode, then makes the dentry persistent. Link resolution gets the mount PID namespace, converts `current` to a namespace-local TGID, allocates a decimal string, and frees it through a delayed call.

## Dependencies
Depends on PID namespaces, scheduler task PID helpers, slab allocation, VFS symlink delayed-call handling, and proc internal initialization.

## Integration points
`root.c` calls `proc_self_init()` at boot and `proc_setup_self()` for every proc superblock. `proc_net_init()` creates `/proc/net` as `self/net`, relying on this link.

## Risks
Allocation happens in both normal and RCU-walk contexts; failure returns `-ENOMEM` or `-ECHILD` as appropriate. If the current task has no TGID in the mount PID namespace, the link returns `-ENOENT`.

## Test/build signals
Runtime signals include `/proc/self` resolving to the current process directory inside nested PID namespaces, stable inode number across mounts after init, correct behavior during RCU path walk fallback, and a boot error if setup allocation fails.
