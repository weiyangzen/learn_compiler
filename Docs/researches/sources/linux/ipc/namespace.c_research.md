# Research: sources/linux/ipc/namespace.c

## Purpose
`namespace.c` implements IPC namespace creation, reference management, teardown, `/proc/ns/ipc` operations, and namespace installation. It coordinates System V IPC objects, POSIX mqueue mounts, sysctls, user namespace ownership, namespace accounting, and deferred cleanup.

## Important APIs/Data Structures
Key exported functions are `copy_ipcs()`, `free_ipcs()`, and `put_ipc_ns()`. Internal lifecycle helpers include `create_ipc_ns()`, `free_ipc_ns()`, and the workqueue-backed `free_ipc()`. `free_ipc_work` and `free_ipc_list` defer namespace destruction until after mounts are made inaccessible and an RCU grace period has elapsed. `ipcns_operations` implements proc namespace get/put/install/owner callbacks.

## Control Flow
`copy_ipcs()` either increments the existing namespace reference or creates a new IPC namespace for `CLONE_NEWIPC`. Creation charges the user namespace ucount, allocates and initializes namespace common state, creates the mqueue namespace mount, registers mqueue and IPC sysctls, initializes SysV message/semaphore/shared-memory state, and adds the namespace to the namespace tree. Failure unwinds each initialized component in reverse order.

`put_ipc_ns()` drops a reference under `mq_lock` when it may be the last reference, clears mqueue superblock namespace info, removes the namespace from the namespace tree, and schedules deferred freeing. The worker makes mqueue mounts short-term, waits for RCU readers, then calls `free_ipc_ns()`, which releases mqueue mounts, exits sem/msg/shm namespaces, retires sysctls, decrements ucounts, drops the user namespace, and frees memory.

## Dependencies
The file depends on IPC namespace structures, user namespace ucounts, RCU, workqueues, mqueue mount lifecycle from `mqueue.c`, sysctl setup from `ipc_sysctl.c` and `mq_sysctl.c`, SysV lifecycle from `msg.c`, `sem.c`, and `shm.c`, namespace tree helpers, and proc namespace infrastructure.

## Integration Points
Process clone/unshare/setns paths call `copy_ipcs()` and proc namespace operations. SysV IPC object teardown uses `free_ipcs()` with subsystem-specific free callbacks. Mqueue VFS code uses `mq_lock` and namespace references that are coordinated here. The namespace tree receives raw namespace additions/removals for observability.

## Risks
The main risk is lifetime ordering: mqueue files can outlive tasks in the namespace, so `mq_lock`, RCU, and deferred work are used to avoid use-after-free. Namespace creation must unwind partially initialized sysctls and mounts exactly once. Ucount exhaustion retry logic depends on flushing pending frees before failing new namespace creation. `ipcns_install()` must require `CAP_SYS_ADMIN` in both source and target user namespaces.

## Test/Build Signals
Build coverage requires `CONFIG_IPC_NS`. Runtime tests should cover clone/unshare with and without `CLONE_NEWIPC`, ucount limit exhaustion, setns permission failures, namespace teardown with open mqueue files, cleanup of sem/msg/shm objects on namespace exit, sysctl retirement, and stable `/proc/<pid>/ns/ipc` get/put behavior.
