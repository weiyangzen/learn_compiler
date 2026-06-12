# Research: sources/linux/security/yama/yama_lsm.c

## Purpose
Implements the Yama LSM, primarily system-wide ptrace relationship restrictions with optional `PR_SET_PTRACER` exceptions and a sysctl control.

## Important APIs/Data Structures
Defines LSM hooks for `ptrace_access_check`, `ptrace_traceme`, `task_prctl`, and `task_free`. Important data structures include `ptrace_relation`, `access_report_info`, the `ptracer_relations` RCU list, `ptrace_scope`, and `/proc/sys/kernel/yama/ptrace_scope` sysctl table.

## Control Flow
`PR_SET_PTRACER` adds, replaces, or removes per-tracee exceptions. Attach checks switch on `ptrace_scope`: disabled, relational descendant/exception/capability, capability-only, or no-attach. Traceme checks reject only stricter modes. Task exit marks matching exception records invalid and schedules cleanup.

## Dependencies
Uses LSM hooks, ptrace/prctl UAPI constants, task RCU traversal, spinlocks, workqueues, task-work deferred reporting, sysctl, capabilities, and namespace-aware permission helpers.

## Integration Points
Registered with `DEFINE_LSM(yama)` and enabled by `SECURITY_YAMA`. Exposes policy through `kernel/yama/ptrace_scope` when `CONFIG_SYSCTL` is present and stacks with other LSM decisions.

## Risks
Relationship lookup mixes RCU traversal with invalidation and deferred free; locking changes must preserve safety. Reporting command lines can sleep, so it is deferred via task work except for kernel threads. Raising ptrace scope to maximum locks the sysctl maximum path.

## Test/Build Signals
Build signal is `CONFIG_SECURITY_YAMA`. Runtime signals include boot log `Yama: becoming mindful.`, sysctl registration, ptrace attach/traceme allow-deny behavior at all four scopes, and ratelimited audit notices.
