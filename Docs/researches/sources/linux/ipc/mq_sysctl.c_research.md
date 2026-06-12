# Research: sources/linux/ipc/mq_sysctl.c

## Purpose
`mq_sysctl.c` registers per-IPC-namespace sysctls under `/proc/sys/fs/mqueue` for POSIX message queue limits and defaults. It lets each IPC namespace control queue count, message count, message size, and default queue attributes.

## Important APIs/Data Structures
The static `mq_sysctls[]` table defines `queues_max`, `msg_max`, `msgsize_max`, `msg_default`, and `msgsize_default`. Limit variables `msg_max_limit_min/max` and `msg_maxsize_limit_min/max` bind sysctl min/max validation to the POSIX mqueue hard limits. Public lifecycle functions are `setup_mq_sysctls()` and `retire_mq_sysctls()`.

## Control Flow
`setup_mq_sysctls()` initializes the namespace's `mq_set`, duplicates the static table, rewrites each data pointer from `init_ipc_ns` fields to the target namespace fields, and registers the table under `fs/mqueue`. Ownership and permission callbacks map access through the namespace's user namespace root uid/gid. If allocation or registration fails, the function frees the temporary table and retires the sysctl set. `retire_mq_sysctls()` unregisters the table, retires the set, and frees the duplicated table.

## Dependencies
The file depends on sysctl infrastructure, IPC namespace fields, current task namespace lookup, user namespace credential mapping, and POSIX mqueue constants from kernel headers. It is built separately from `mqueue.c` so sysctl support can be configured independently.

## Integration Points
`mqueue.c` initializes initial/default queue limits in `mq_init_ns()`, and mqueue creation enforces these namespace fields. `namespace.c` calls `setup_mq_sysctls()` during IPC namespace creation and `retire_mq_sysctls()` during teardown. User space uses the registered files in `/proc/sys/fs/mqueue` to tune later `mq_open()` creations.

## Risks
Pointer remapping is the central correctness risk: non-initial namespaces must not share writable data with `init_ipc_ns`. Permission calculations must reflect namespace root rather than global root. `queues_max` uses `proc_dointvec` without min/max extras, so callers must rely on downstream queue creation checks for meaningful behavior if unreasonable values are written.

## Test/Build Signals
Build coverage requires `CONFIG_POSIX_MQUEUE_SYSCTL`. Runtime signals include successful registration in the initial namespace, isolated values in newly created IPC namespaces, correct min/max rejection for message count and message size fields, and queue creation behavior changing after sysctl updates. Teardown should unregister `fs/mqueue` entries without dangling table memory.
