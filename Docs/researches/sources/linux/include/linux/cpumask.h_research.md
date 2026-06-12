# Research: sources/linux/include/linux/cpumask.h

## Purpose
This header implements the main CPU mask API: bitmap-backed CPU sets, global CPU topology masks, iteration helpers, parsing/printing, allocation helpers, and CPU online/present/possible/active accessors.

## Important APIs/data structures
It exposes global masks such as `cpu_possible_mask`, `cpu_online_mask`, `cpu_enabled_mask`, `cpu_present_mask`, `cpu_active_mask`, and `cpu_dying_mask`. Core helpers include `cpumask_first*()`, `cpumask_next*()`, `for_each_cpu*()` macros, set/clear/test operations, boolean set operations, weight/subset/intersection checks, parse/list parse helpers, off-stack allocation helpers, and CPU state setters. It also defines `CPU_MASK_ALL`, `CPU_MASK_NONE`, `CPU_MASK_CPU0`, and sysfs file-size limits.

## Control flow
Most operations inline to bitmap primitives over `small_cpumask_bits`, `large_cpumask_bits`, or `nr_cpumask_bits` depending on performance and correctness needs. CPU topology flows through boot initialization of possible/present masks and runtime changes to online, enabled, active, and dying masks. UP builds collapse many loops and counts to CPU0 constants.

## Dependencies
It depends on atomic, bitmap, cleanup, cpumask types, GFP types, NUMA, threads, generic types, and architecture bug handling.

## Integration points
This is a foundational API for scheduler, hotplug, interrupts, cpufreq, cpuidle, cpusets, NUMA, drivers, and sysfs CPU map/list exports.

## Risks
Only `nr_cpu_ids` bits are valid for most runtime operations; copying full `NR_CPUS` storage where an off-stack mask was allocated can corrupt memory. Debug checks catch out-of-range CPUs only with `CONFIG_DEBUG_PER_CPU_MAPS`. Concurrent CPU hotplug requires external locking for stable snapshots.

## Test/build signals
Build coverage should include UP, SMP, `CONFIG_CPUMASK_OFFSTACK`, large `NR_CPUS`, and debug per-CPU maps. Runtime signals include CPU hotplug mask updates, cpumap/cpulist sysfs output, allocation/free paths, and iterator correctness.
