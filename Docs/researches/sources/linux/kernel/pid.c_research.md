# Research: sources/linux/kernel/pid.c

## Purpose
`pid.c` implements PID allocation, lookup, task attachment, pidfd creation/access, PID namespace sysctls, and PID allocator initialization. It is the core mapping layer between numeric PIDs in namespaces and `struct pid` objects/tasks.

## Important APIs/Data Structures
- `struct pid init_struct_pid` and `struct pid_namespace init_pid_ns` seed PID state for the initial namespace.
- `pidmap_lock` serializes IDR modifications across namespaces.
- Lifetime APIs: `put_pid()`, `free_pid()`, `free_pids()`, and `alloc_pid()`.
- Lookup APIs: `find_pid_ns()`, `find_vpid()`, `pid_task()`, `find_task_by_pid_ns()`, `find_task_by_vpid()`, `find_get_task_by_vpid()`, `find_get_pid()`, `find_ge_pid()`, `pid_nr_ns()`, `pid_vnr()`, `__task_pid_nr_ns()`, and `task_active_pid_ns()`.
- Task linkage APIs: `attach_pid()`, `detach_pid()`, `change_pid()`, `exchange_tids()`, and `transfer_pid()`.
- pidfd APIs and syscalls: `pidfd_get_pid()`, `pidfd_get_task()`, `pidfd_open()`, and `pidfd_getfd()`.
- Sysctl APIs: `register_pidns_sysctls()` and `unregister_pidns_sysctls()`.

## Control Flow
`alloc_pid()` validates requested `set_tid` values and checkpoint/restore capabilities, allocates a level-sized PID object, preloads IDR memory, allocates numeric IDs from the active PID namespace up to init, enforces that PID 1 is first in a new namespace, rejects dead namespaces, publishes the PID into each namespace IDR, activates the namespace, and adds pidfs state. Failure paths remove any partially allocated IDs and release namespace/cache references. Task attach/change functions update PID hlist membership under `tasklist_lock`. pidfd syscalls resolve `struct pid`, enforce flags and ptrace permissions where needed, then create pidfd files or duplicate a target task fd. PID namespace sysctls clone the `pid_table` per namespace and bind permissions/ownership to the active PID namespace's user namespace.

## Dependencies
- IDR, pid namespace, pidfs, tasklist locking, RCU, refcount, anon inode, file descriptor, and ptrace infrastructure.
- `linux/pid_namespace.h` provides namespace layout and constants such as `PIDNS_ADDING`.
- Sysctl support exposes `kernel/pid_max` and `kernel/cad_pid` per namespace.
- `uapi/linux/pidfd.h` provides pidfd flag and self constants.

## Integration Points
- `copy_process()` and exit paths allocate/free PIDs and attach/detach task PID links.
- `/proc`, signal delivery, process-group/session code, and pidfd APIs use PID lookup helpers.
- PID namespace creation/destruction in `pid_namespace.c` depends on per-level PID caches and namespace sysctls.
- pidfs is prepared, added, removed, and freed around PID lifetime.

## Risks
- PID allocation spans multiple namespace IDRs; partial allocation cleanup must stay exact.
- Lookup helpers require RCU or tasklist locking as documented.
- Namespace death uses the historical `-ENOMEM` signal; changing it can break userspace expectations.
- This source contains duplicated `arg_set_tid_size--` and duplicated `result = pid_task(...)` in the shown subset, which may alter set_tid handling or indicate merge noise needing review.

## Test/Build Signals
- Build should include pidfd, sysctl, proc sysctl, and namespace configurations.
- Runtime tests should cover normal PID allocation/free, requested TIDs, PID namespace init PID constraints, dead namespace allocation failure, PID wrap/cursor behavior, pidfd open/getfd, and cad_pid updates.
- Lockdep/RCU tests should validate lookup helpers are called under the documented protections.
