# Research: sources/linux/include/linux/pid_namespace.h

## Purpose
`pid_namespace.h` defines PID namespace state and lifecycle APIs, including allocation limits, child reaper tracking, namespace sysctls, memfd noexec inheritance, and namespace teardown/reboot operations.

## Important APIs/Data Structures
- `MAX_PID_NS_LEVEL` caps nested PID namespace depth.
- Optional `MEMFD_NOEXEC_SCOPE_*` constants define per-namespace memfd execution policy when sysctl and memfd support are enabled.
- `struct pid_namespace` contains the PID IDR, allocation count, sysctl data, child reaper, PID slab cache, level, `pid_max`, parent pointer, accounting pin, user namespace, ucounts, reboot code, namespace common data, and cleanup work item.
- `PIDNS_ADDING` marks namespace allocation state.
- APIs include `to_pid_ns()`, `get_pid_ns()`, `pidns_memfd_noexec_scope()`, `copy_pid_ns()`, `zap_pid_ns_processes()`, `reboot_pid_ns()`, `put_pid_ns()`, `pidns_is_ancestor()`, `task_active_pid_ns()`, `pidhash_init()`, `pid_idr_init()`, and pid namespace sysctl registration helpers.

## Control Flow
When creating tasks with `CLONE_NEWPID`, `copy_pid_ns()` creates or rejects a new namespace depending on configuration. PID allocation and lookup use the namespace IDR and parent chain. During namespace teardown, `zap_pid_ns_processes()` terminates members and work/RCU cleanup releases state. Memfd noexec scope is computed by walking parent namespaces and taking the maximum scope.

## Dependencies
The header depends on scheduler, bug, mm, workqueue, thread limits, nsproxy, namespace common structures, and IDR. It is gated by `CONFIG_PID_NS` for full namespace support and includes stubs otherwise.

## Integration Points
It integrates process creation, container PID isolation, sysctl handling, user namespaces, ucounts limits, BSD process accounting, memfd policy, pid allocation, and reboot semantics inside PID namespaces.

## Risks
Namespace parent/child relationships and refcounts must be correct to avoid leaks or use-after-free. Disabled `CONFIG_PID_NS` stubs reject `CLONE_NEWPID` with `-EINVAL`, so callers must handle that. Child reaper handling is security and correctness sensitive because PID 1 semantics differ inside namespaces.

## Test/Build Signals
Build signals include `CONFIG_PID_NS` enabled/disabled, sysctl, memfd, and accounting combinations. Runtime signals include PID namespace creation, nested namespace limits, namespace reboot, child reaper exit behavior, memfd noexec policy inheritance, and namespace cleanup after all tasks exit.
