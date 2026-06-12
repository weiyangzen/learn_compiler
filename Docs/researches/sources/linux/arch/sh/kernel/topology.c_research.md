# Research: sources/linux/arch/sh/kernel/topology.c

## Purpose
Publishes basic SH CPU topology and sysfs CPU device registration.

## Important APIs/Data Structures
- Key functions: `cpu_coregroup_map()`, `arch_update_cpu_topology()`, `topology_init()`, `for_each_present_cpu()`
- Exported symbols: `cpu_core_map`

## Control Flow
cpu_coregroup_map() currently returns all possible CPUs as one core group, arch_update_cpu_topology() copies that result into the exported per-CPU cpu_core_map array, and topology_init() registers each present CPU device and, in non-SMP NUMA cases, associates cpu0 with additional nodes.

## Dependencies
- Included headers indicate dependencies on `linux/cpu.h`, `linux/cpumask.h`, `linux/init.h`, `linux/percpu.h`, `linux/topology.h`, `linux/node.h`, `linux/nodemask.h`, `linux/export.h`.
- Lifecycle hooks are wired through initcalls: `topology_init`.

## Integration Points
Feeds generic topology and sysfs CPU infrastructure through cpu_coregroup_mask(), register_cpu(), and register_cpu_under_node().

## Risks
The topology policy is intentionally simplistic. It works for the documented SH-X3 multicore assumption but can misdescribe newer hardware if core-group discovery becomes more complex and this file is not updated.

## Test/Build Signals
- Build signals are the exported cpu_core_map symbol and subsys_initcall(topology_init). Runtime signals are populated CPU sysfs entries and coherent topology masks for sched/topology consumers.
- Observed initcall hooks in the source: `topology_init`.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
