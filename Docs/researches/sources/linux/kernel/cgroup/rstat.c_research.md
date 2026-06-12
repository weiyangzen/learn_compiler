# Research: sources/linux/kernel/cgroup/rstat.c

## Purpose
This file implements cgroup rstat, the scalable per-CPU recursive statistics framework. It tracks which cgroups or subsystem states have changed, flushes updated subtrees into aggregate counters, backs base CPU time statistics, and exposes BPF kfuncs for rstat-aware collectors.

## Important APIs and Data Structures
Important per-CPU structures are `struct css_rstat_cpu` and `struct cgroup_rstat_base_cpu`. Global state includes `rstat_base_lock` and `rstat_backlog_list`; each subsystem can also have its own rstat lock and per-CPU llist. Public APIs include `css_rstat_updated()`, `css_rstat_flush()`, `css_rstat_init()`, `css_rstat_exit()`, `ss_rstat_init()`, `__cgroup_account_cputime()`, `__cgroup_account_cputime_field()`, and `cgroup_base_stat_cputime_show()`.

## Control Flow
Writers update per-CPU stats, then call `css_rstat_updated()` with preemption disabled. That function inserts the per-CPU rstat node into a lockless per-CPU backlog list if it is not already queued. Flushers call `css_rstat_flush()`, which iterates possible CPUs, takes the rstat lock, converts the backlog into an updated tree, builds a child-before-parent flush list for the requested subtree, and calls either base-stat flushing or the subsystem `css_rstat_flush` callback.

Base cgroup CPU time accounting updates per-CPU `bstat` fields under a u64 stats sequence lock and marks the cgroup self css updated. Display of `cpu.stat` flushes the self subtree, locks the base stats, adjusts cputime, converts nanoseconds to microseconds, and prints usage fields. For the root cgroup, stats are synthesized directly from global per-CPU kernel cpustat data.

## Dependencies
The file depends on cgroup internals, per-CPU allocation, lockless llist APIs, spinlocks, RCU-safe css lifetime through cgroup core, u64 stats synchronization, scheduler cputime accounting, BPF/BTF kfunc registration, cgroup tracepoints, and optional `CONFIG_SCHED_CORE` force-idle accounting.

## Integration Points
Subsystems opt into rstat by providing `css_rstat_flush`; their css instances are initialized by `css_rstat_init()`. Cgroup base stats use the self css. BPF tracing programs can call the registered kfuncs `css_rstat_updated()` and sleepable `css_rstat_flush()`, and can attach to the weak `bpf_rstat_flush()` hook.

## Risks
The lockless update path is reentrant across interrupts and NMIs and relies on the llist node self-pointer protocol. Some architectures cannot safely update from NMI context, so updates are ignored there. Flush ordering must ensure children are flushed before parents. `css_rstat_exit()` must flush and verify no updated links remain before freeing per-CPU memory. Missing memory barriers are acceptable for current users but documented as a requirement for stricter updater/flusher guarantees.

## Test and Build Signals
Build coverage should include cgroup rstat users, BPF/BTF kfunc support, and `CONFIG_SCHED_CORE` on and off. Runtime tests should account CPU time to nested cgroups, read `cpu.stat`, exercise subsystem rstat callbacks, stress concurrent updates and flushes across CPUs, unload or delete cgroups after updates, and verify BPF kfunc registration and tracing hooks.
