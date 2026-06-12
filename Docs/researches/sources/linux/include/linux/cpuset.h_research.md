# Research: sources/linux/include/linux/cpuset.h

## Purpose
This header declares the cpuset interface used to constrain tasks to CPU and memory-node sets. It provides fast static-branch checks, task CPU/memory allowance helpers, memory allocation retry sequencing, and scheduler-domain rebuild hooks.

## Important APIs/data structures
Important APIs include `cpusets_enabled()`, `cpuset_inc()`, `cpuset_dec()`, `cpuset_init*()`, `cpuset_update_active_cpus()`, `cpuset_cpus_allowed*()`, `cpuset_mems_allowed()`, `cpuset_zone_allowed()`, `read_mems_allowed_begin()`, `read_mems_allowed_retry()`, and `set_mems_allowed()`. Static keys track pre-enable, enabled, and insane-configuration states.

## Control flow
When cpusets are enabled, CPU and memory decisions consult task cpuset state. Memory allocation callers can begin a mems-allowed read sequence, attempt allocation, and retry if a concurrent cpuset update made the decision stale. Disabled builds return broad masks and direct scheduler-domain partitioning stubs.

## Dependencies
It depends on scheduler, topology, task, cpumask, nodemask, mm, MMU context, and jump-label support.

## Integration points
The header integrates cgroups/cpusets, scheduler domains, page allocator zone checks, NUMA memory policy, deadline task accounting, proc status reporting, and CPU hotplug rebuilds.

## Risks
Static branch ordering is important to avoid deadlocks in IRQ-disabled retry loops. Memory masks can change concurrently, so callers making allocation decisions must use the begin/retry protocol. Disabled stubs intentionally allow broad access and can mask cpuset-only bugs.

## Test/build signals
Coverage comes from `CONFIG_CPUSETS`, `CONFIG_CPUSETS_V1`, cgroup cpuset operations, CPU hotplug, scheduler domain rebuilds, and NUMA allocation tests. Lockdep should verify cpuset lock usage.
