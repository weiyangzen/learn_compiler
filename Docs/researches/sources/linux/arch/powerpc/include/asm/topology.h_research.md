# Research: sources/linux/arch/powerpc/include/asm/topology.h

## Purpose
NUMA and CPU-topology helper layer for PowerPC packages, dies, sibling masks, and node distance handling. The header comment frames it as If zone_reclaim_mode is enabled, a RECLAIM_DISTANCE of 10 will mean that all zones on all nodes will be eligible for zone_reclaim() Fall back to node 0 if nid is unset (it should be, except bugs).

## Important APIs/Data Structures
Key callable entry points include `pcibus_to_node`, `cpu_relative_distance`, `__node_distance`, `dump_numa_cpu_topology`, `sysfs_add_device_to_node`, `sysfs_remove_device_from_node`, `update_numa_cpu_lookup_table`, `early_cpu_to_node`. Important data structures or enums include `device`, `device_node`, `drmem_lmb`, `pci_bus`, `cpumask`. Important compile-time constants/macros include `_ASM_POWERPC_TOPOLOGY_H`, `RECLAIM_DISTANCE`, `cpumask_of_node`, `cpumask_of_pcibus`, `node_distance`, `topology_physical_package_id`, `topology_sibling_cpumask`, `topology_core_cpumask`. Its direct include surface ties it to `asm/mmzone.h`, `asm-generic/topology.h`, `asm/cputable.h`, `asm/smp.h`, `linux/cpu_smt.h`, `linux/cpumask.h`.

## Control Flow
These declarations sit on hot control-flow paths. Boot or scheduler code sets up per-CPU state first, then helpers such as `pcibus_to_node`, `cpu_relative_distance`, `__node_distance`, `dump_numa_cpu_topology`, `sysfs_add_device_to_node`, `sysfs_remove_device_from_node` participate in secondary CPU bring-up, context switching, topology queries, and low-level thread flag handling.

## Dependencies
Direct include dependencies are `asm/mmzone.h`, `asm-generic/topology.h`, `asm/cputable.h`, `asm/smp.h`, `linux/cpu_smt.h`, `linux/cpumask.h`, `asm/cputhreads.h`. Conditional compilation is visibly shaped by `CONFIG_NUMA`, `CONFIG_PCI`, `CONFIG_HOTPLUG_CPU`, `CONFIG_SMP`, `CONFIG_PPC_SPLPAR`, `CONFIG_PPC64`, `CONFIG_HOTPLUG_SMT`.

## Integration Points
This header plugs into scheduler, hotplug, interrupt, and boot code that must agree on CPU numbering, topology masks, low-level thread flags, and how lazy architectural state is saved or restored.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_NUMA`, `CONFIG_PCI`, `CONFIG_HOTPLUG_CPU`, `CONFIG_SMP`, `CONFIG_PPC_SPLPAR`, `CONFIG_PPC64`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `pcibus_to_node`, `cpu_relative_distance`, `__node_distance`, `dump_numa_cpu_topology`.
