# Research: sources/linux/fs/proc/inode.c

## Purpose
Implements procfs inode allocation, eviction, superblock operations, proc directory entry lifetime rundown, and the VFS operation adapters that dispatch regular proc files to `struct proc_ops`.

## Important APIs/data structures
`proc_init_kmemcache()` creates caches for `struct proc_inode`, `struct pde_opener`, and `struct proc_dir_entry`. `proc_sops` is the procfs `super_operations` table. `proc_entry_rundown()` coordinates removal of dynamic proc entries. `proc_get_inode()` builds an inode from a `struct proc_dir_entry`. The file also defines adapter `file_operations` variants for normal, read-iter, and compat proc files.

## Control flow
Proc inode allocation initializes `PROC_I()` fields, and eviction clears page cache, drops PID tracking through `proc_pid_evict_inode()`, and delegates sysctl cleanup to `proc_sys_evict_inode()`. Regular file operations either call permanent entries directly or pin dynamic entries with `use_pde()`/`unuse_pde()`. Open tracks files with release hooks in `pde_openers`; removal uses `proc_entry_rundown()` and `close_pdeo()` to force release hooks safely before an entry disappears.

## Dependencies
Depends on slab caches, VFS inode/file/superblock APIs, seq/proc operation conventions, completions, spinlocks, PID proc helpers, sysctl proc helpers, and the internal proc types from `internal.h`.

## Integration points
`root.c` installs `proc_sops` in proc superblocks. `generic.c` allocates and registers `proc_dir_entry` objects later materialized by `proc_get_inode()`. PID and sysctl code store per-inode state in `struct proc_inode` and rely on this file for final cleanup.

## Risks
The dynamic entry rundown protocol is concurrency-sensitive: missed `use_pde()` accounting or opener tracking can call module hooks after unregister. Permanent entries bypass this protection and must truly outlive users. `proc_get_inode()` assumes `proc_dir_entry` mode, operation table, and flags are internally consistent.

## Test/build signals
Build coverage requires `CONFIG_PROC_FS`, compat ioctl combinations, and sysctl/PID proc users. Runtime signals include safe removal of proc entries while files are open, correct `/proc/mounts` option rendering for `hidepid`, `gid`, and `subset=pid`, and absence of stale dentries after PID or sysctl invalidation.
