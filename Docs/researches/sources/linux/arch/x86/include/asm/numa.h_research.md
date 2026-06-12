# Research: sources/linux/arch/x86/include/asm/numa.h

## Purpose
Defines the x86 NUMA mapping helpers and declarations that connect APIC IDs, CPUs, and nodes during topology discovery and CPU hotplug.

## Important APIs/Data Structures
- `numa_off`, `__apicid_to_node`, `numa_nodes_parsed`, and `numa_phys_nodes_parsed` are the core exported topology state variables.
- `set_apicid_to_node()`, `numa_cpu_node()`, `numa_set_node()`, `numa_clear_node()`, `init_cpu_to_node()`, `numa_add_cpu()`, `numa_remove_cpu()`, `init_gi_nodes()`, and `num_phys_nodes()` are the main helper entry points.
- `debug_cpumask_set_cpu()` is available under `CONFIG_DEBUG_PER_CPU_MAPS`.

## Control Flow
- When `CONFIG_NUMA` is disabled, most helpers become stubs and `numa_cpu_node()` falls back to `NUMA_NO_NODE` while `num_phys_nodes()` returns 1.
- The comments emphasize that the raw `__apicid_to_node` map may be overridden by platform logic, so callers should use the accessors rather than poking it directly.

## Dependencies
- Depends on nodemask support, topology definitions, and APIC constants.

## Integration Points
- Used during NUMA topology parsing, CPU/node map setup, and CPU hotplug updates.
- Acts as the bridge between low-level APIC discovery and the generic node mapping maintained by the scheduler and MM.

## Risks
- Topology bugs here affect scheduler placement and memory-locality decisions globally.
- The distinction between the raw APIC-to-node map and higher-level accessors is important on systems that override firmware-provided mappings.

## Test/Build Signals
- The main build signals are `CONFIG_NUMA` and `CONFIG_DEBUG_PER_CPU_MAPS`.
- Validation comes from correct node topology on boot and correct updates during CPU hotplug.
