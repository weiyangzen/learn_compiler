# Research: sources/linux/include/linux/nsproxy.h

## Purpose
`nsproxy.h` defines the per-task container for namespace pointers and the helper structure used while installing a new namespace set. It is the central task-facing aggregate for mount, UTS, IPC, PID-for-children, network, time, and cgroup namespaces.

## Important APIs/Data Structures
- `struct nsproxy` contains a reference count and pointers to the namespaces shared by a task group.
- `init_nsproxy` is the boot-time namespace proxy.
- `struct nsset` carries clone/unshare flags, a prospective `nsproxy`, filesystem state, and credentials.
- `nsset_cred()` returns mutable credentials only when `CLONE_NEWUSER` is part of the namespace operation.

## Control Flow
Tasks normally share an `nsproxy` while all namespace pointers match. Clone or unshare operations allocate or copy an `nsproxy`, populate changed namespace slots, and then install it under the task locking rules documented in the header. `nsset` carries partial construction state through validation and commit paths.

## Dependencies
The header depends on refcounting, spinlocks, and scheduler definitions. It forward-declares concrete namespace structures, `fs_struct`, and uses `struct cred` through declarations from scheduler/credential includes.

## Integration Points
Fork, clone, unshare, setns, procfs namespace reporting, and nsfs active-reference tracking all consume `struct nsproxy`. Namespace implementations update their own pointers through this aggregate when a task joins or creates a namespace.

## Risks
The access rules are strict: only the current task may change its namespace pointers, and task locking is required when changing `tsk->nsproxy` or inspecting another task. PID namespaces are split between active PID namespace accessors and the `pid_ns_for_children` pointer, which can confuse code that expects all namespaces to be read directly from `nsproxy`.

## Test/Build Signals
Runtime tests should exercise clone/unshare/setns combinations and verify namespace sharing breaks only when requested. Lockdep and refcount debugging should remain clean when reading another task's namespaces and when task groups drop their last `nsproxy` reference.
