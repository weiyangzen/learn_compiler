# Research: sources/linux/init/init_task.c

## Purpose
`init_task.c` defines the statically allocated initial task, signal state, signal handler table, credentials, group info, optional shadow call stack, and fallback initial `thread_info`.

## Important APIs/data structures
- `init_signals` initializes the first thread group's signal state, timers, resource limits, PID links, and cgroup locks.
- `init_sighand` initializes default signal dispositions and signal lock state.
- `init_groups` and `init_cred` define root credentials and full initial capability sets.
- `struct task_struct init_task` is the exported initial task object.
- `init_thread_info` is emitted when `CONFIG_THREAD_INFO_IN_TASK` is disabled.

## Control flow
There is no runtime algorithm; this file supplies compile-time initializers consumed by the scheduler and process-management core before dynamic allocation is available. The first task points to itself as parent/group leader, uses `init_mm`, `init_fs`, `init_files`, root credentials, initial PID, and config-specific scheduler/RCU/tracing/security fields.

## Dependencies
It depends on many core initializer macros from scheduler, credentials, PID, namespace, file, memory, audit, RCU, tracing, seccomp, livepatch, NUMA, and architecture thread headers.

## Integration points
`init_task` is the anchor for process lists, PID 0/swapper context, kernel thread inheritance, scheduler class state, credentials, namespaces, filesystems, and architecture initial thread state.

## Risks
Initializer drift is high risk because missing a field can break boot before diagnostics are available. Many fields are conditional on config symbols, so changes must preserve all build combinations. Credentials intentionally start as root with full capabilities.

## Test/build signals
Build signals include successful compilation across scheduler, RCU, tracing, cgroup, security, and architecture configs. Runtime signals are early boot reaching scheduler initialization and the exported `init_task` symbol being available to core kernel code.
