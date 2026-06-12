# Research: sources/linux/fs/proc/namespaces.c

## Purpose
Implements `/proc/<pid>/ns`, exposing namespace symlinks for a process and resolving them through namespace operations.

## Important APIs/data structures
`ns_entries[]` lists enabled `struct proc_ns_operations` instances. `proc_ns_link_inode_operations` provides `readlink`, `get_link`, and no-chmod setattr behavior. `proc_ns_dir_operations` and `proc_ns_dir_inode_operations` implement directory iteration and lookup.

## Control flow
Directory reads get the target task, emit dot entries, then instantiate one symlink per enabled namespace operation via `proc_fill_cache()`. Lookup matches the dentry name against `ns_entries` and creates a proc PID inode carrying `ns_ops`. `readlink` and `get_link` enforce ptrace read access before calling `ns_get_name()` or `ns_get_path()`.

## Dependencies
Depends on namespace subsystems selected by config, ptrace access checks, proc PID inode helpers, dentry operations, and nsfs path/name helpers.

## Integration points
PID directory code uses the exported inode/file operation tables for the `ns` subdirectory. Namespace-specific implementations provide the operations in `ns_entries`.

## Risks
Access control is central: namespace links must not disclose information when `ptrace_may_access()` fails. The enabled entry list changes with kernel config, so userspace cannot assume every namespace file exists. RCU-walk link resolution returns `-ECHILD` because it needs blocking work.

## Test/build signals
Build coverage should include combinations of net, UTS, IPC, PID, user, cgroup, and time namespaces. Runtime signals include correct symlink targets, denied access across ptrace restrictions, lookup/readdir agreement, and stable behavior when the task exits.
