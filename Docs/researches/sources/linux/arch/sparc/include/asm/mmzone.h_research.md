# Research: sources/linux/arch/sparc/include/asm/mmzone.h

## Purpose
Declares NUMA lookup tables used by SPARC64 memory-management code when `CONFIG_NUMA` is enabled.

## Important APIs/Data Structures
- `numa_cpu_lookup_table[]`.
- `numa_cpumask_lookup_table[]`.

## Control Flow
NUMA-aware code indexes these lookup tables to map CPUs to NUMA nodes and retrieve per-node CPU masks.

## Dependencies
- Present only under `CONFIG_NUMA`.
- Includes `<linux/cpumask.h>`.

## Integration Points
NUMA initialization, scheduling, and memory placement logic on SPARC64 use these externs.

## Risks
Small surface area, but bad table initialization would distort every NUMA decision downstream.

## Test/Build Signals
Build signal is successful NUMA-enabled SPARC64 compilation. Runtime signal is coherent CPU-to-node mapping.
