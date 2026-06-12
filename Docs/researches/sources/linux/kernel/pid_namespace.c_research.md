# Research: sources/linux/kernel/pid_namespace.c

## Purpose
`pid_namespace.c` implements PID namespace creation, destruction, process teardown inside a PID namespace, namespace reboot semantics, checkpoint/restore sysctl support, and `proc_ns_operations` for active and child PID namespace views.

## Important APIs/Data Structures
- `pid_ns_cachep` allocates `struct pid_namespace`; `pid_cache[]` stores per-level `struct pid` caches.
- `create_pid_cachep()` creates level-specific PID object caches.
- `create_pid_namespace()`, `copy_pid_ns()`, and `put_pid_ns()` manage namespace lifecycle.
- `destroy_pid_namespace_work()` tears down namespaces asynchronously and can cascade parent destruction.
- `zap_pid_ns_processes()` kills and reaps remaining tasks when namespace init exits.
- `reboot_pid_ns()` maps namespace-local reboot commands to signals and exits the caller.
- `pidns_operations` and `pidns_for_children_operations` define proc namespace get/put/install/owner/get-parent hooks.
- `pid_namespaces_init()` initializes caches, sysctls, and the init PID namespace tree entry.

## Control Flow
Creating a PID namespace validates user namespace ancestry and nesting depth, charges ucounts, allocates and initializes namespace state, creates the level-specific PID cache, initializes `ns_common`, registers PID namespace sysctls, links parent/user namespace refs, inherits memfd noexec policy, and adds the namespace to the namespace tree. `copy_pid_ns()` either references the old namespace or creates a child only when the current active PID namespace matches. `put_pid_ns()` schedules work when the namespace refcount reaches zero; the worker destroys the namespace and may continue up the parent chain. `zap_pid_ns_processes()` disables new PID allocation, ignores SIGCHLD, sends SIGKILL to remaining namespace tasks, waits for children, then sleeps until only init-related PIDs remain. `pidns_install()` enforces capability and ancestry before replacing `pid_ns_for_children`.

## Dependencies
- PID allocator APIs from `pid.c`, user namespaces/ucounts, proc namespace operations, sysctl, reboot constants, wait APIs, and namespace tree registration.
- `pid_sysctl.h` optionally registers VM memfd noexec sysctl support.
- Tasklist locking, RCU, signals, wait, and accounting are used during namespace shutdown.
- Checkpoint/restore support gates `ns_last_pid`.

## Integration Points
- `nsproxy.c` calls `copy_pid_ns()` for clone/unshare and PID namespace install hooks for `setns()`.
- `pid.c` allocates PIDs from each namespace's IDR and wakes namespace init during teardown.
- Procfs exposes `pid` and `pid_for_children` namespace files through the operation tables.
- Namespace tree code indexes PID namespaces through `ns_tree_add()`/`ns_tree_remove()`.

## Risks
- PID namespace init is special; killing or reaping logic must keep `child_reaper` valid until all namespace tasks disappear.
- `pidns_install()` must not allow moving to an unrelated or ancestor-breaking namespace.
- Namespace destruction is asynchronous; parent refcount cascading must remain balanced.
- This source contains an extra standalone comment terminator in the `zap_pid_ns_processes()` region as shown, which is a build-level risk.

## Test/Build Signals
- Build should cover `CONFIG_PID_NS`, `CONFIG_CHECKPOINT_RESTORE`, `CONFIG_SYSCTL`, and `CONFIG_MEMFD_CREATE`.
- Runtime tests should create nested PID namespaces, fork PID 1 first, exit namespace init, verify remaining tasks are killed/reaped, and exercise namespace-local reboot.
- Proc namespace tests should cover `setns()` into PID-for-children, parent lookup permissions, and `ns_last_pid` checkpoint/restore behavior.
