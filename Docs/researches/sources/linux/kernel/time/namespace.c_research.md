# Research: sources/linux/kernel/time/namespace.c

## Purpose
`namespace.c` implements time namespace lifecycle and proc namespace operations. It allows tasks to see adjusted monotonic and boottime clocks, create `time_for_children` namespaces with offsets, install namespaces, freeze offsets on entry, and expose or update offsets through proc interfaces.

## Important APIs/Data Structures
Important exported or external-facing functions include `do_timens_ktime_to_host()`, `copy_time_ns()`, `free_time_ns()`, `timens_on_fork()`, `proc_timens_show_offsets()`, `proc_timens_set_offset()`, and `time_ns_init()`. Global `timens_offset_lock` serializes offset writers and namespace entry. `init_time_ns` is the initial namespace with frozen offsets. The file registers `timens_operations` and `timens_for_children_operations` as `struct proc_ns_operations`.

## Control Flow
`copy_time_ns()` returns a reference to the old namespace unless `CLONE_NEWTIME` is requested, in which case `clone_time_ns()` allocates a namespace, charges the user namespace ucount, allocates optional VDSO VVAR state, initializes `ns_common`, copies old offsets, and adds it to the namespace tree.

`timens_install()` requires a single-threaded current task and `CAP_SYS_ADMIN` in both involved user namespaces, then installs the target namespace as both active and child time namespace. `timens_on_fork()` moves a child into `time_ns_for_children` and calls `timens_commit()` when active and child namespaces differ.

`proc_timens_set_offset()` validates capability, clock IDs, absolute range after applying the requested offset to current monotonic/boottime, then takes `timens_offset_lock` and writes offsets only if they have not been frozen.

## Dependencies
The file depends on time namespace structures, user namespaces and ucounts, task/nsproxy locking, proc namespace infrastructure, namespace tree tracking, VDSO allocation hooks from `namespace_internal.h`, and timekeeping accessors.

## Integration Points
`timens_ktime_to_host()` users convert namespace absolute times back to host time. Fork and namespace installation paths use `copy_time_ns()` and `timens_on_fork()`. Procfs reads/writes use the show/set helpers. VDSO commit is delegated to `namespace_vdso.c`.

## Risks
Offsets become immutable once frozen; allowing writes after VDSO setup or task entry would create inconsistent userspace time views. Capability checks span user namespaces and proc file credentials. Range validation must avoid `ktime_t` overflow. Lifetime management combines refs, ucounts, namespace tree removal, VDSO page free, and RCU free.

## Test/Build Signals
Runtime signals include correct `time` and `time_for_children` proc namespace behavior, offset write denial after freeze, `CLONE_NEWTIME` ucount enforcement, and correct conversion for monotonic/boottime absolute sleeps. Build coverage depends on the time namespace and optional VDSO implementation.
