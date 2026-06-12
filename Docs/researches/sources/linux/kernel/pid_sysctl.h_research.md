# Research: sources/linux/kernel/pid_sysctl.h

## Purpose
`pid_sysctl.h` provides optional PID-namespace-scoped VM sysctl support for memfd no-exec policy. It is included by `pid_namespace.c` so PID namespace initialization can register the relevant sysctl table when configured.

## Important APIs/Data Structures
- `pid_mfd_noexec_dointvec_minmax()` is the sysctl handler for `vm.memfd_noexec`.
- `pid_ns_ctl_table_vm[]` defines the `memfd_noexec` sysctl entry, bounds, mode, and initial data pointer.
- `register_pid_ns_sysctl_table_vm()` registers the VM table when both `CONFIG_SYSCTL` and `CONFIG_MEMFD_CREATE` are enabled; otherwise it is an empty inline stub.

## Control Flow
On a read or write, the handler resolves the current task's active PID namespace, copies the ctl table, rejects writes without `CAP_SYS_ADMIN` in that namespace's user namespace, computes the effective parent-enforced minimum, exposes the effective current scope through a stack variable, and delegates parsing/range checking to `proc_dointvec_minmax()`. Successful writes update the namespace's `memfd_noexec_scope`. Initialization calls `register_sysctl("vm", pid_ns_ctl_table_vm)` from PID namespace init.

## Dependencies
- `linux/pid_namespace.h` supplies `task_active_pid_ns()`, namespace policy fields, and `pidns_memfd_noexec_scope()`.
- Sysctl helpers and constants provide range handling and `SYSCTL_ZERO`/`SYSCTL_TWO`.
- Memfd support controls whether this header emits real code or stubs.

## Integration Points
- `pid_namespace.c` calls `register_pid_ns_sysctl_table_vm()` during `pid_namespaces_init()`.
- Newly created PID namespaces inherit parent memfd noexec policy in `create_pid_namespace()`.
- Memfd creation policy consults the per-PID-namespace scope maintained here.

## Risks
- The handler intentionally prevents lowering enforcement below the parent scope; incorrect parent calculation would weaken namespace policy.
- The table is registered under `vm`, while permission checks are PID namespace aware through the active task.
- The header contains function definitions, so it is intended for controlled inclusion rather than broad inclusion from many translation units.

## Test/Build Signals
- Build should cover enabled and disabled combinations of `CONFIG_SYSCTL` and `CONFIG_MEMFD_CREATE`.
- Runtime tests should verify reads reflect max(current, parent), unprivileged writes fail, writes outside 0..2 fail, and child namespaces cannot reduce parent enforcement.
