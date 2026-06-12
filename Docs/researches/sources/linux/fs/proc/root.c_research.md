# Research: sources/linux/fs/proc/root.c

## Purpose
Implements procfs mount context parsing, superblock creation, root directory behavior, and global procfs initialization.

## Important APIs/data structures
`struct proc_fs_context` stores mount options: PID namespace, hidepid mode, gid, and pid-only subset. `proc_fs_type` registers the filesystem. `proc_root_init()` initializes procfs globally. `proc_root` is the root `proc_dir_entry`. `proc_root_operations` and `proc_root_inode_operations` combine static proc entries with dynamic PID directories.

## Control flow
Mount parsing handles `gid=`, `hidepid=`, `subset=pid`, and optional `pidns=`. `proc_fill_super()` allocates `proc_fs_info`, applies options, configures the superblock, creates the root inode, then installs persistent `self` and `thread-self` symlinks. Root readdir emits static entries first, then PID directories starting at `FIRST_PROCESS_ENTRY`. Global init creates standard directories and mount points, initializes proc net/tty/sys, then registers the filesystem.

## Dependencies
Depends on fs_context parsing, PID and user namespaces, proc inode/super ops, proc generic registration, proc net/sys/tty init, credentials, and VFS mount APIs.

## Integration points
This is the procfs entry point for mount and boot-time setup. It coordinates with `inode.c`, `self.c`, `thread_self.c`, `proc_net.c`, `proc_sysctl.c`, `proc_tty.c`, and PID directory code.

## Risks
Mount options are security-sensitive, especially `hidepid`, `gid`, and `pidns`. `pidns=` cannot be reconfigured because proc namespace pointers are read without pervasive RCU protection. Root directory ordering and link counts are userspace-visible.

## Test/build signals
Build coverage should include PID namespace support and no-PIDNS fallback. Runtime signals include successful proc mounts with each option, denied invalid `pidns=` targets, correct `/proc` link count including processes, `/proc/self` and `/proc/thread-self` availability, and root readdir showing both static entries and PIDs.
