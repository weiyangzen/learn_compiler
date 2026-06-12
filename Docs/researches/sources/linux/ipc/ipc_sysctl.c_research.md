# Research: sources/linux/ipc/ipc_sysctl.c

## Purpose
`ipc_sysctl.c` registers per-IPC-namespace `/proc/sys/kernel` sysctls for System V IPC limits and behavior. It exposes shared-memory, message-queue, semaphore, and checkpoint/restore id controls while ensuring each IPC namespace sees and modifies its own `struct ipc_namespace` fields.

## Important APIs/Data Structures
The core table is `ipc_sysctls[]`, containing entries such as `shmmax`, `shmall`, `shmmni`, `shm_rmid_forced`, `msgmax`, `msgmni`, `auto_msgmni`, `msgmnb`, and `sem`. With checkpoint/restore enabled, it also exposes `sem_next_id`, `msg_next_id`, and `shm_next_id`. Public lifecycle functions are `setup_ipc_sysctls()` and `retire_ipc_sysctls()`. Global tunables `ipc_mni`, `ipc_mni_shift`, and `ipc_min_cycle` are adjusted by the early `ipcmni_extend` parameter.

## Control Flow
`setup_ipc_sysctls()` initializes a sysctl set rooted in the caller's IPC namespace, duplicates the static table, rewrites `init_ipc_ns` data pointers to the target namespace, and registers the table under `kernel`. Permission and ownership callbacks map sysctl files to the namespace's root uid/gid and grant special checkpoint/restore write behavior for next-id controls. `retire_ipc_sysctls()` unregisters and frees the duplicated table. The initcall registers the initial namespace table.

Special handlers add behavior beyond basic integer parsing: `proc_ipc_dointvec_minmax_orphans()` destroys orphaned shm segments when `shm_rmid_forced` becomes true, `proc_ipc_auto_msgmni()` preserves a no-op legacy knob, and `proc_ipc_sem_dointvec()` rolls back `semmni` if `sem_check_semmni()` rejects the new semaphore limits.

## Dependencies
The file depends on sysctl infrastructure, IPC namespace fields, user namespace ownership mapping, current task namespace lookup, shared-memory orphan cleanup, semaphore limit validation, and checkpoint/restore capability checks when configured.

## Integration Points
Namespace creation in `namespace.c` calls `setup_ipc_sysctls()` and namespace teardown calls `retire_ipc_sysctls()`. `shm.c` observes `shm_rmid_forced` and supplies `shm_destroy_orphaned()`. `sem.c` supplies semaphore limit validation. SysV message, semaphore, and shared-memory syscalls consume the namespace limit fields configured through this table.

## Risks
Incorrect pointer rewriting would make non-initial namespaces modify `init_ipc_ns`. Permission callbacks are security-sensitive because sysctls are visible across user namespaces. The `sem` handler must restore the old `semmni` value on validation failure to avoid a partially applied sysctl write. `shm_rmid_forced` has destructive side effects when toggled on.

## Test/Build Signals
Build signals require `CONFIG_SYSVIPC_SYSCTL`; checkpoint/restore adds next-id entries. Runtime tests should verify per-namespace isolation of `/proc/sys/kernel/{shm*,msg*,sem}`, rejection of out-of-range values, rollback on invalid semaphore limits, one-time warning/no-op behavior for `auto_msgmni`, orphaned shm cleanup after enabling `shm_rmid_forced`, and `ipcmni_extend` changing early boot IPCMNI values.
