# Research: sources/linux/fs/proc/array.c

## Purpose
`array.c` formats per-task status, stat, statm, and optional children information for procfs. It provides the show functions used by `/proc/<pid>/status`, `/proc/<pid>/stat`, `/proc/<pid>/statm`, and thread-specific variants wired from `base.c`.

## Important APIs/Data Structures
Important exported/internal APIs include `proc_task_name()`, `render_sigset_t()`, `proc_pid_status()`, `proc_tid_stat()`, `proc_tgid_stat()`, `proc_pid_statm()`, and, under `CONFIG_PROC_CHILDREN`, `proc_tid_children_operations`. The file reads `struct task_struct`, `struct signal_struct`, `struct mm_struct`, credentials, signal sets, pid namespaces, CPU masks, capabilities, seccomp state, and memory statistics.

## Control Flow
`proc_pid_status()` prints a structured multi-line status file: name, task state, memory fields when an mm exists, signals, capabilities, seccomp/speculation state, CPU masks, cpuset status, context switches, and arch thread features. `do_task_stat()` builds the compact historical `/proc/<pid>/stat` line, gathering tty, parent/session IDs, faults, CPU time, start time, memory addresses, and exit code with ptrace-gated address disclosure. `proc_pid_statm()` emits memory sizing fields from `task_statm()`. Optional children iteration uses seq operations to walk first-level children under `tasklist_lock`.

## Dependencies
The file depends on scheduler/task APIs, pid namespaces, credentials, ptrace access checks, signal locking, mm helpers from task memory code, cpuset and capability formatting, seccomp configuration, time namespaces, and `seq_file`. It includes `"internal.h"` for proc task/memory helper declarations.

## Integration Points
`base.c` references this file's show functions in pid-entry tables for `status`, `stat`, `statm`, and optional `children`. User-space tools such as ps, top, procps, and monitoring agents depend on the exact field order and disclosure behavior of these outputs.

## Risks
The biggest risk is ABI compatibility: `/proc/<pid>/stat` field order and formatting are longstanding userspace contracts. Several fields are intentionally zeroed or permission-gated to avoid information leaks. Lock ordering around `task_lock()`, `lock_task_sighand()`, RCU credential reads, and `get_task_mm()` must avoid races with exiting tasks. Children listing is explicitly approximate and can miss tasks during concurrent exits.

## Test/Build Signals
Build signals include configurations with and without `CONFIG_PROC_CHILDREN`, `CONFIG_SECCOMP`, namespace support, and architecture hooks. Runtime signals include valid output from `/proc/self/status`, `/proc/self/stat`, `/proc/self/statm`, permission-gated fields when reading other tasks, correct namespace pid columns, and optional `/proc/<pid>/task/<tid>/children` behavior.
