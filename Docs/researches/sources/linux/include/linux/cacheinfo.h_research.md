# Research: sources/linux/include/linux/cacheinfo.h

## Purpose
Defines cache topology data structures and query helpers for per-CPU cache hierarchy discovery and sysfs exposure.

## Important APIs/Data Structures
`enum cache_type` distinguishes instruction, data, unified, and no-cache leaves. `struct cacheinfo` describes cache identity, type, level, line size, sets, ways, partitioning, size, shared CPU mask, attributes, firmware token, and private state. `struct cpu_cacheinfo` aggregates per-CPU leaves.

## Control Flow
External functions discover levels, populate leaves, detect attributes, and fetch firmware data. Inline helpers require the CPU hotplug lock, search a CPU's leaves for a level, and return the cache ID when available.

## Dependencies
Includes bitops, CPU hotplug lock assertions, cpumask types, and SMP helpers; optionally includes architecture cache type helpers.

## Integration Points
Used by topology code, sysfs cache attributes, scheduler/topology consumers, and architecture or firmware discovery paths such as ACPI PPTT.

## Risks
Callers of level helpers must hold the CPU hotplug lock. Incomplete firmware data can make cache IDs unavailable or sysfs nodes disabled.

## Test/Build Signals
Build varies with ACPI PPTT and architecture cache aliasing configs. Runtime tests should inspect sysfs cache topology, shared CPU masks, cache IDs, and hotplug behavior.
