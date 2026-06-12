# Research: sources/linux/include/linux/ipc_namespace.h

## Purpose
This header defines Linux IPC namespace state for SysV IPC and POSIX message queues. It packages namespace-local ID allocators, limits, sysctl state, mount references, user namespace ownership, and reference-count helpers.

## Important APIs and Data Structures
`struct ipc_ids` tracks active IPC objects with an IDR, sequence number, rhashtable, and locking. `struct ipc_namespace` contains three IPC ID sets, semaphore/message/shared-memory limits, POSIX mqueue counters and sysctls, user namespace references, and `struct ns_common`. APIs include `copy_ipcs()`, `get_ipc_ns()`, `get_ipc_ns_not_zero()`, `put_ipc_ns()`, `mq_init_ns()`, `setup_mq_sysctls()`, `retire_mq_sysctls()`, `setup_ipc_sysctls()`, and `retire_ipc_sysctls()`.

## Control Flow
Namespace creation calls `copy_ipcs()` and initializes mqueue/sysctl state. Users take references through `get_ipc_ns()` variants and drop them with `put_ipc_ns()`. Sysctl setup/retirement is compiled in only when the relevant IPC or mqueue sysctl options are enabled.

## Dependencies
The header depends on namespace infrastructure, IDR, rwsem, notifiers, rhashtable types, sysctl, percpu counters, and feature flags such as `CONFIG_IPC_NS`, `CONFIG_SYSVIPC`, and `CONFIG_POSIX_MQUEUE`.

## Integration Points
It connects IPC object management to namespace cloning, user namespaces, mqueuefs, proc/sysctl registration, and memory/accounting limits.

## Risks
Fallback behavior when `CONFIG_IPC_NS` is disabled rejects `CLONE_NEWIPC` but otherwise returns the existing namespace without reference changes. Counter and sysctl lifetime must match namespace teardown.

## Test/Build Signals
Builds should cover IPC namespace enabled and disabled variants plus SysV IPC and POSIX mqueue combinations. Tests should exercise clone flags, refcounting, sysctl visibility, mqueue limits, and orphaned shared-memory cleanup.
