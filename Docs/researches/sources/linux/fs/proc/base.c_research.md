# Research: sources/linux/fs/proc/base.c

## Purpose
`base.c` implements the per-process and per-thread portion of procfs: `/proc/<pid>`, `/proc/<pid>/task/<tid>`, many pid-specific regular files, symlinks, directories, permissions, pid dentry lifetime, and lookup/readdir logic. It is the main bridge between task state and procfs VFS objects.

## Important APIs/Data Structures
Important APIs include `proc_nochmod_setattr()`, `proc_mem_open()`, `task_dump_owner()`, `proc_pid_evict_inode()`, `proc_pid_make_inode()`, `pid_getattr()`, `pid_update_inode()`, `pid_delete_dentry()`, `proc_fill_cache()`, `tgid_pidfd_to_pid()`, `proc_flush_pid()`, `proc_pid_lookup()`, `proc_pid_readdir()`, and `set_proc_pid_nlink()`. Key data structures are `struct pid_entry`, `struct proc_inode`, `struct pid`, `struct task_struct`, pid-entry arrays such as `tgid_base_stuff` and `tid_base_stuff`, and file operation tables for pid directories, task directories, and special files like `mem`.

## Control Flow
Top-level `/proc` numeric lookup calls `proc_pid_lookup()`, parses the dentry name as a tgid, finds a task in the mounted pid namespace, applies hidepid policy, and instantiates a directory inode with `proc_pid_instantiate()`. Directory reads use `proc_pid_readdir()` to emit `self`, `thread-self`, then visible tgids via `next_tgid()` and `proc_fill_cache()`. Inside a pid directory, `proc_pident_lookup()` and `proc_pident_readdir()` scan static `pid_entry` tables and instantiate files through `proc_pident_instantiate()`. Task subdirectories use similar lookup/readdir flow but require thread-group membership. Special file implementations open or read task-specific state, such as `/proc/<pid>/mem`, cmdline, limits, OOM knobs, LSM attrs, namespace id maps, coredump filters, and I/O accounting.

## Dependencies
The file depends on scheduler, pid namespace, credentials, ptrace, mm, cgroup, cpuset, namespace, audit, LSM, oom, timer, KSM, user namespace, and seq_file APIs. It also depends on proc internals from `"internal.h"` and fd directory operations from `"fd.h"`. Numerous entries are guarded by Kconfig symbols such as `CONFIG_NET`, `CONFIG_SECURITY`, `CONFIG_USER_NS`, `CONFIG_PROC_PAGE_MONITOR`, and `CONFIG_TASK_IO_ACCOUNTING`.

## Integration Points
This file wires together show functions from `array.c`, fd operations from `fd.c`, namespace operations, proc net operations, memory-map operations, and architecture hooks. It supplies the dynamic pid side consumed by proc root readdir code and provides `proc_flush_pid()` so task exit can invalidate stale proc dentries.

## Risks
Permission behavior is security-critical. The file explicitly warns that proc permissions must be checked at operation time because task credentials and dumpability can change after open. `hidepid`, ptrace checks, same-thread-group exceptions, and id-map file permissions must stay coherent. Lifetime handling is also fragile: task, pid, mm, and dentry references must survive concurrent exit without leaking stale entries. `/proc/<pid>/mem` access is high risk because `FOLL_FORCE` behavior is controlled by config and early boot override.

## Test/Build Signals
Build signals come from compiling many configuration combinations around security, namespaces, MMU, KSM, stacktrace, kallsyms, proc page monitoring, and task I/O accounting. Runtime signals include correct `/proc` pid listing under hidepid modes, stale pid dentry invalidation after exit, `/proc/self` and task directory traversal, permission behavior for setuid/non-dumpable tasks, `/proc/<pid>/mem` read/write restrictions, and correct presence/absence of optional pid entries.
