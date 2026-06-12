# Research: sources/linux/include/asm-generic/numa.h

## Purpose
Provides generic NUMA node mapping and CPU-to-node fallback helpers.

## Important APIs/Data Structures
- Inline functions: `numa_store_cpu_info`, `numa_add_cpu`, `numa_remove_cpu`, `arch_numa_init`, `early_map_cpu_to_node`, `early_cpu_to_node`.
- Macros and aliases: `NR_NODE_MEMBLKS`, `node_distance(a, b)`.
- Data declarations: 3 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`numa_store_cpu_info()`, `numa_add_cpu()`, `numa_remove_cpu()`, `arch_numa_init()`, `early_map_cpu_to_node()`, `early_cpu_to_node()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_DEBUG_PER_CPU_MAPS`, `CONFIG_NUMA`, `CONFIG_NUMA_EMU`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_DEBUG_PER_CPU_MAPS`, `CONFIG_NUMA`, `CONFIG_NUMA_EMU`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- The main risk is treating this fallback as universally correct: many asm-generic headers are defaults that an architecture may need to override for correctness or performance.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_DEBUG_PER_CPU_MAPS`, `CONFIG_NUMA`, `CONFIG_NUMA_EMU`.
