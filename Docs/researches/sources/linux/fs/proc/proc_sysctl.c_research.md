# Research: sources/linux/fs/proc/proc_sysctl.c

## Purpose
Implements `/proc/sys`, the VFS-facing sysctl registry, including table registration, directory lookup, file reads/writes, polling, namespace-aware links, unregister lifetime handling, and kernel command-line sysctl application.

## Important APIs/data structures
`struct ctl_table_header`, `struct ctl_dir`, and `struct ctl_node` form an rb-tree-backed sysctl directory hierarchy guarded by `sysctl_lock`. Public APIs include `register_sysctl_mount_point()`, `register_sysctl_sz()`, `__register_sysctl_table()`, `__register_sysctl_init()`, `unregister_sysctl_table()`, `setup_sysctl_set()`, `retire_sysctl_set()`, `proc_sys_poll_notify()`, `sysctl_is_alias()`, and `do_sysctl_args()`. `proc_sys_file_operations` and directory inode/file ops provide VFS integration.

## Control flow
Registration validates table entries, creates missing directories with `sysctl_mkdir_p()`, inserts table entries into rb-trees, and optionally creates links from non-default sets into the default tree. Lookup grabs a live header, resolves links, and instantiates proc inodes. Reads and writes copy data through a kernel buffer, run BPF cgroup sysctl hooks, then call the table's `proc_handler`. Unregistration marks headers, waits for active users, invalidates dentries, erases rb-tree nodes, and frees with RCU.

## Dependencies
Depends on sysctl core types and handlers, procfs, VFS dentries/inodes, BPF cgroup sysctl hooks, security/credentials, mount helpers, kmemleak, lockdep, RCU, and kernel command-line parsing.

## Integration points
`root.c` calls `proc_sys_init()` to create `/proc/sys`. Kernel subsystems register sysctl tables through the exported APIs. `inode.c` delegates sysctl inode eviction back to `proc_sys_evict_inode()`.

## Risks
Table lifetime and dcache invalidation are subtle because sysctls can unregister while files are open and namespaced sets can expose duplicate names. The permission model intentionally does not grant all root writes. Handler contracts require stable `ctl_table` storage until unregister completes.

## Test/build signals
Build requires `CONFIG_PROC_SYSCTL` for real code. Runtime signals include registration/unregistration under concurrent reads, correct mode and poll behavior, rejected invalid tables with diagnostics, command-line `sysctl.*=` application, BPF hook interaction, and no stale dentries after namespaced sysctl removal.
