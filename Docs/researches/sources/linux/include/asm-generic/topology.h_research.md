# Research: sources/linux/include/asm-generic/topology.h

## Purpose
Defines generic CPU topology, node, package, and scheduler-domain fallback macros.

## Important APIs/Data Structures
- Macros and aliases: `cpu_to_node(cpu)`, `set_numa_node(node)`, `set_cpu_numa_node(cpu, node)`, `cpu_to_mem(cpu)`, `cpumask_of_node(node)`, `pcibus_to_node(bus)`, `cpumask_of_pcibus(bus)`, `set_numa_mem(node)`, `set_cpu_numa_mem(cpu, node)`.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Configuration branches visible here include `CONFIG_HAVE_MEMORYLESS_NODES`, `CONFIG_NUMA`. Architecture-provided symbols can short-circuit defaults through guards such as `CONFIG_NUMA`, `cpu_to_mem`, `cpu_to_node`, `cpumask_of_node`, `cpumask_of_pcibus`, `pcibus_to_node`, `set_cpu_numa_mem`, `set_cpu_numa_node`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_HAVE_MEMORYLESS_NODES`, `CONFIG_NUMA`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_HAVE_MEMORYLESS_NODES`, `CONFIG_NUMA`.
