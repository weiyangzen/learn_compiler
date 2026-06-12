# Research: sources/linux/kernel/sched/cpuacct.c

## Purpose
`cpuacct.c` implements the legacy CPU accounting cgroup controller. It tracks aggregate, per-CPU, user, and system CPU time for a cgroup hierarchy and exposes those values through legacy cgroup files.

## Important APIs/Data Structures
- `enum cpuacct_stat_index` defines user and system accounting buckets.
- `struct cpuacct` embeds `struct cgroup_subsys_state` plus per-CPU `cpuusage` totals and per-CPU `struct kernel_cpustat`.
- `cpuacct_css_alloc()` and `cpuacct_css_free()` create and destroy controller state.
- `cpuacct_cpuusage_read()` and `cpuacct_cpuusage_write()` read/reset per-CPU totals and selected cpustat buckets.
- `cpuacct_charge()` charges execution runtime up the cpuacct hierarchy.
- `cpuacct_account_field()` charges a specific `enum cpu_usage_stat` field for non-root groups.
- `files[]` defines legacy files such as `usage`, `usage_user`, `usage_sys`, `usage_percpu`, `usage_all`, and `stat`.

## Control Flow
On cgroup creation, the root controller returns static root state backed by global kernel cpustat and root per-CPU usage, while child cgroups allocate independent per-CPU usage and cpustat storage. Scheduler cputime paths call `cpuacct_charge()` with the rq lock held to add raw runtime to the task's group and all parents. Field-specific cputime paths call `cpuacct_account_field()` to add user, nice, system, IRQ, and softirq time to every non-root group.

Reads iterate all possible CPUs and aggregate the requested bucket. Per-CPU seq files print one value per possible CPU. `usage_all` prints a table with CPU, user, and system columns. `stat` builds a `task_cputime`, uses `cputime_adjust()` with the cgroup's previous cputime state, and reports clock ticks. Writes to `usage` accept only zero and reset child cgroup counters.

## Dependencies
The file depends on cgroup legacy controller APIs, per-CPU allocation, scheduler runqueue locks, `task_css()`, `struct kernel_cpustat`, cputime adjustment helpers, and cpuacct hooks reached through `cgroup_account_cputime_field()`.

## Integration Points
- Registered as `cpuacct_cgrp_subsys` with early initialization and `legacy_cftypes`.
- Called from generic cputime accounting through cgroup accounting hooks.
- Shares root accounting with global `kernel_cpustat`; child cgroups maintain separate per-CPU copies.
- User-visible integration is the legacy cgroup v1 cpuacct file interface.

## Risks
On 32-bit builds, 64-bit per-CPU reads and writes are protected by the rq lock; missed locking would produce torn values. Reset intentionally skips the root cpuacct to avoid clearing global kernel accounting. Hierarchical charging walks parent links, so incorrect task-to-cgroup resolution would misattribute all ancestors. `stat` uses adjusted time, while raw `usage*` files expose nanosecond counters, so consumers must not assume identical units or adjustment rules.

## Test/Build Signals
Build signals include `CONFIG_CGROUP_CPUACCT` and both 32-bit and 64-bit configurations. Runtime checks should create nested cpuacct cgroups, run user and kernel workload, verify parent accumulation, compare `usage_percpu*` with aggregate files, confirm `usage_all` formatting, reset a child with `echo 0 > usage`, reject nonzero writes with `-EINVAL`, and confirm the root cpuacct cannot be reset through this path.
