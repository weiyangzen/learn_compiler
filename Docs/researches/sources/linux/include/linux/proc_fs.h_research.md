# Research: sources/linux/include/linux/proc_fs.h

## Purpose
Defines the procfs creation, removal, operation, mount, namespace, and seq-file helper interface used by kernel subsystems that expose state under `/proc`.

## Important APIs/Data Structures
Important structures are `struct proc_ops`, `enum proc_hidepid`, `enum proc_pidonly`, and `struct proc_fs_info`. APIs include `proc_mkdir()`, `proc_create()`, `proc_create_data()`, seq/single/net variants, `proc_remove()`, `remove_proc_subtree()`, `pde_data()`, `proc_pid_ns()`, and `proc_ns_file()`.

## Control Flow
With `CONFIG_PROC_FS`, declarations bind to procfs implementation. Without it, creation helpers return `NULL`, removal is a no-op, and pidfd conversion returns `ERR_PTR(-EBADF)`. `proc_net_mkdir()` funnels into `_proc_mkdir()` with network-private data.

## Dependencies
Includes compiler, types, and VFS headers; references seq_file, pid namespaces, BPF iterator state, superblocks, inodes, and files.

## Integration Points
Used by proc entry providers, network namespaces, BPF iterators, `/proc/<pid>` architecture status hooks, and procfs mount option handling.

## Risks
Callers must handle `CONFIG_PROC_FS=n` stubs, lifetime of private data, mandatory `proc_lseek` semantics, and namespace-sensitive visibility through hidepid and pidonly settings.

## Test/Build Signals
Signals include procfs-enabled and disabled builds, module and built-in builds for `PROC_ENTRY_PERMANENT`, seq-file read tests, netns proc entries, and proc entry removal tests.
