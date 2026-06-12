# Research: sources/linux/arch/arm/kernel/topology.c

## Purpose
This file builds ARM CPU topology and capacity information for the scheduler, especially on heterogeneous systems described by device tree.

## Important APIs/data structures
- `store_cpu_topology(unsigned int cpuid)`.
- `init_cpu_topology(void)`.
- DT capacity helpers: `parse_dt_topology()`, `update_cpu_capacity()`.
- Data structures: `struct cpu_efficiency`, `table_efficiency[]`, `__cpu_capacity`, `middle_capacity`, `cap_from_dt`.

## Control flow
`init_cpu_topology()` resets the shared topology table, publishes a write barrier, and optionally parses DT CPU capacity information. DT parsing either accepts explicit DT capacity data via `topology_parse_cpu_capacity()` or falls back to estimating capacity from a per-core efficiency table and `clock-frequency`. It then computes a normalization factor so an average CPU lands near `SCHED_CAPACITY_SCALE`.

`store_cpu_topology()` reads MPIDR, derives thread/core/package IDs based on MT/SMP format bits, updates scheduler-visible CPU scale when needed, logs the resulting topology, and refreshes sibling masks.

## Dependencies
- Generic scheduler topology and arch_topology helpers.
- Device tree CPU node lookup and clock-frequency properties.
- ARM MPIDR decoding macros.

## Integration points
- Called from `smp.c` when CPUs boot.
- Feeds scheduler load-balancing and capacity-aware placement.

## Risks
- Capacity estimation fallback is heuristic and only knows a small table of CPU types.
- Incorrect MPIDR decoding or stale sibling masks would mislead scheduler topology.

## Test/build signals
- Strongly influenced by `CONFIG_OF`.
- Runtime signals include `CPU%u: thread ..., socket ...` logs and capacity-aware scheduling behavior on big.LITTLE systems.
