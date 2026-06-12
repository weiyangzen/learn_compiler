# Research: sources/linux/kernel/nsproxy.c

## Purpose
`nsproxy.c` owns `struct nsproxy`, the per-task bundle of namespace pointers. It creates, copies, switches, and frees namespace sets for `clone()`, `unshare()`, `exec()`, task exit, credential changes, and the `setns()` syscall.

## Important APIs/Data Structures
- `init_nsproxy` seeds init task namespace pointers for UTS, IPC, PID-for-children, cgroup, net, and time namespaces.
- `create_nsproxy()` and `nsproxy_free()` allocate/free the slab object and drop each namespace reference.
- `create_new_namespaces()` copies individual namespace types in kernel ordering.
- `copy_namespaces()`, `unshare_nsproxy_namespaces()`, `switch_task_namespaces()`, `exit_nsproxy_namespaces()`, and `exec_task_namespaces()` are lifecycle entry points.
- `struct nsset` carries a temporary namespace set, credentials, and optional `fs_struct` during `setns()`.
- `setns()` accepts either a proc namespace file or pidfd and commits a validated namespace set.

## Control Flow
`copy_namespaces()` fast-paths by taking a reference to the existing nsproxy when no namespace changes are requested and time namespaces do not require exec-time transition. Otherwise it checks capabilities and incompatible flags, creates a new namespace set, performs time namespace fork handling when needed, activates namespace refs, and installs it on the task. `unshare_nsproxy_namespaces()` validates flags/capabilities, converts the empty-mount namespace flag, and returns a newly created nsproxy for the caller to install. `setns()` opens the fd, derives requested flags from a namespace fd or validates pidfd flags, builds a temporary `nsset`, validates each requested namespace through `proc_ns_operations::install`, and commits at the point of no return by updating creds, fs roots, IPC/time side effects, task nsproxy, and perf namespace state.

## Dependencies
- Namespace copy/put helpers from mount, UTS, IPC, PID, cgroup, net, and time namespace subsystems.
- `linux/proc_ns.h` and namespace `install` operations for `setns()`.
- `linux/file.h`, pidfd helpers, and syscall infrastructure for fd-based entry.
- Credential, fs, cgroup, perf, and task locking primitives.
- `linux/nstree.h` active-reference helpers via nsproxy and credential switching.

## Integration Points
- Process creation and unshare paths use this file to construct namespace membership.
- `setns()` bridges proc namespace fds and pidfds into namespace installation.
- Time namespace commit/fork hooks are coordinated here.
- `switch_task_namespaces()` is the central task namespace pointer update used by exit and commit paths.

## Risks
- Namespace creation has many staged failure labels; missing a put on one path leaks namespace references.
- `setns()` validation must snapshot target task namespaces carefully to avoid races with task exit.
- PID namespace installation is constrained by ancestry; relaxing this would let tasks escape PID namespace semantics.
- This source contains an extra `#endif` in the shown `validate_nsset()` region; as-is, that is a preprocessor/build risk for this subset.

## Test/Build Signals
- Build matrices should include namespace feature toggles because much of validation is `CONFIG_*` gated.
- Runtime tests should cover `clone()`, `unshare()`, `exec()` with time namespaces, proc-ns `setns()`, pidfd `setns()`, and failure cleanup.
- Permission signals include `-EPERM` for missing `CAP_SYS_ADMIN`, `-EINVAL` for unsupported flags or invalid namespace ancestry, and `-ESRCH` for exiting pidfd targets.
