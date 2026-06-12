# Research: sources/linux/kernel/auditsc.c

## Purpose
`auditsc.c` implements Linux syscall auditing support. It decides whether a task/syscall/io_uring operation should be audited, records per-syscall context such as arguments, names, inodes, credentials, IPC, message queues, capabilities, seccomp, and netfilter events, and emits audit records at syscall or io_uring completion.

## Important APIs/Data Structures
- Global knobs: `audit_n_rules` counts active rules and `audit_signals` enables signal target collection.
- Aux records: `audit_aux_data`, `audit_aux_data_pids`, and `audit_aux_data_bprm_fcaps` hold extra event payloads chained from `audit_context`.
- Path/tree support: `audit_tree_refs`, `put_tree_ref()`, `grow_tree_refs()`, `match_tree_refs()`, and `free_tree_refs()` cache audit tree chunks touched during path handling.
- Filtering helpers: `audit_filter_rules()`, `audit_filter_task()`, `audit_filter_syscall()`, `audit_filter_uring()`, `audit_filter_inodes()`, `audit_match_perm()`, `audit_match_filetype()`, and `audit_field_compare()`.
- Context lifecycle: `audit_alloc()`, `audit_alloc_context()`, `audit_reset_context()`, `__audit_free()`, `__audit_syscall_entry()`, `__audit_syscall_exit()`, `__audit_uring_entry()`, and `__audit_uring_exit()`.
- Object capture APIs: `__audit_getname()`, `__audit_inode()`, `__audit_file()`, `__audit_inode_child()`, `__audit_sockaddr()`, `__audit_socketcall()`, `__audit_bprm()`, `__audit_mq_*()`, `__audit_ipc_*()`, `__audit_log_bprm_fcaps()`, and `__audit_log_capset()`.
- Event logging APIs: `audit_log_exit()`, `audit_log_uring()`, `audit_core_dumps()`, `audit_seccomp()`, `audit_seccomp_actions_logged()`, and exported `__audit_log_nfcfg()`.

## Control Flow
At task creation, `audit_alloc()` allocates and initializes an `audit_context`, using `audit_filter_task()` to choose disabled/build/record state. On syscall entry, `__audit_syscall_entry()` records architecture, syscall number, arguments, and openat2 state; on exit, `__audit_syscall_exit()` records return status, runs exit/inode filters when needed, logs via `audit_log_exit()`, and resets the context for reuse. io_uring follows a parallel `__audit_uring_entry()` and `__audit_uring_exit()` path, using uring-specific filters and `audit_log_uring()`.

During pathname and object operations, VFS and subsystem hooks call capture APIs that append or update `audit_names` entries, copy inode metadata and file capabilities, record parent/child relationships, and cache tree references. At log time, the code emits SYSCALL/URING, CWD, PATH, PROCTITLE, EXECVE, SOCKADDR, IPC, MQ, capability, module, fanotify, time, seccomp, core dump, and netfilter records as applicable.

## Dependencies
- Internal audit infrastructure from `audit.h`, including `audit_context`, rule lists, inode hash tables, watches, trees, and logging helpers.
- Kernel subsystems: VFS/namei, credentials, capabilities, binfmt, IPC, POSIX mqueue, sockets, seccomp, fanotify, netfilter, timekeeping, and fsnotify.
- LSM hooks for subject/object labels through `security_*lsmprop*()` and `security_audit_rule_match()`.
- RCU-protected audit rule lists and task credential access rules.

## Integration Points
- Entry/exit architecture code calls `__audit_syscall_entry()` and `__audit_syscall_exit()`.
- io_uring calls `__audit_uring_entry()` and `__audit_uring_exit()`.
- VFS/path code calls `__audit_getname()`, `__audit_inode()`, `__audit_inode_child()`, and `__audit_file()`.
- Security, IPC, mqueue, socket, module, fanotify, time, seccomp, and netfilter paths call the matching `__audit_*` functions.
- `__audit_inode_child()` and `__audit_log_nfcfg()` are exported GPL symbols for other kernel objects.

## Risks
- The file is highly stateful: missing a reset/free path can leak names, proctitle buffers, aux records, LSM references, or module strings.
- Filtering depends on correct RCU and credential access context; task-creation filtering is a special case where `tsk->cred` is dereferenced without an external RCU read lock.
- Path auditing depends on careful matching between names, parent entries, inode numbers, and hidden paths; mistakes change audit semantics or omit watched objects.
- This snapshot contains visible truncation/shape concerns in the inspected output around some function boundaries, so compile validation is important before trusting it as buildable source.

## Test/Build Signals
- Build coverage comes from enabling audit support and compiling syscall, VFS, io_uring, IPC, seccomp, netfilter, and LSM combinations.
- Runtime signals include audit rule tests for task, exit, filesystem, inode, uring, and negative filters; execve/proctitle truncation; path create/delete parent-child records; seccomp logs; and netfilter config records.
- Concurrency-sensitive tests should stress rule updates, RCU traversal, task exit, signal fanout, and simultaneous path capture.
