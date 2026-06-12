# Research: sources/linux/arch/arm64/include/asm/topology.h

## Purpose
This header connects arm64 CPU and NUMA topology information to the generic scheduler topology and frequency-invariance infrastructure.

## Important APIs/data structures
Important pieces are `pcibus_to_node()` and `cpumask_of_pcibus(bus)` under `CONFIG_NUMA`, `update_freq_counters_refs()`, the arch overrides for scheduler frequency and capacity accounting (`arch_scale_freq_tick`, `arch_scale_cpu_capacity`, etc.), and `arch_cpu_is_threaded()`, which tests `read_cpuid_mpidr() & MPIDR_MT_BITMASK`.

## Control flow
Most behavior is macro aliasing. The only direct conditional is in `cpumask_of_pcibus()`, which returns `cpu_all_mask` when a PCI bus is not associated with a NUMA node and otherwise maps through `cpumask_of_node()`.

## Dependencies
It depends on cpumask support, optional `asm/numa.h`, `linux/arch_topology.h`, and generic topology helpers.

## Integration points
The scheduler uses these aliases for frequency invariance, CPU capacity, and hardware pressure accounting. NUMA-aware PCI code uses the bus-to-node mapping hook.

## Risks
Topology information directly affects scheduling decisions. Wrong MPIDR threading detection or wrong capacity/frequency hooks can distort load balancing and performance. NUMA fallback to `cpu_all_mask` is simple but important for systems without bus-node mappings.

## Test/build signals
Validation comes from scheduler behavior, topology reporting, and NUMA PCI placement on arm64 systems. There are no local assertions in the header.
