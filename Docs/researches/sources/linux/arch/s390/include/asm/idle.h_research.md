# Research: sources/linux/arch/s390/include/asm/idle.h

## Purpose
Defines the per-CPU accounting structure and exported sysfs attributes used to observe s390 idle behavior.

## Important APIs/data structures
The main type is `struct s390_idle_data`, with counters for idle entries, elapsed idle time, entry timestamps, and multi-threading cycle snapshots. `DECLARE_PER_CPU(struct s390_idle_data, s390_idle)` publishes the per-CPU instance, and `dev_attr_idle_count` plus `dev_attr_idle_time_us` expose user-facing attributes.

## Control flow
There is no active logic here. CPU-idle code records timestamps and counters into `s390_idle`, and sysfs-facing code reads those fields back through the exported device attributes.

## Dependencies
Depends on generic per-CPU and device-attribute infrastructure from the surrounding include graph. The file itself keeps the interface minimal.

## Integration points
Used by the s390 idle loop, CPU performance/accounting paths, and sysfs presentation code.

## Risks
Field semantics must stay aligned with the writers and sysfs readers; if entry/exit code changes without updating this layout, idle reporting becomes misleading. Because the structure is per-CPU, cross-CPU aggregation must also respect concurrency.

## Test/build signals
Signals are mostly runtime: idle counters should move under CPU-idle workloads and the sysfs attributes should read sane values. The header does not provide direct compile-time assertions beyond type compatibility.
