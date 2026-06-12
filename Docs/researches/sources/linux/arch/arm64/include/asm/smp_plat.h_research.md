# Research: sources/linux/arch/arm64/include/asm/smp_plat.h

## Purpose
This header provides SMP-platform helpers for translating MPIDR affinity values into logical CPU indices and for describing the hashed MPIDR space.

## Important APIs/data structures
It defines `struct mpidr_hash`, exports the global `mpidr_hash`, provides `mpidr_hash_size()`, and implements `get_logical_index(u64 mpidr)`.

## Control flow
`mpidr_hash_size()` computes `1 << mpidr_hash.bits`. `get_logical_index()` linearly scans `nr_cpu_ids` and returns the matching logical CPU whose `cpu_logical_map(cpu)` equals the given MPIDR, or `-EINVAL` if none match.

## Dependencies
It depends on `asm/smp.h` for logical-map access and on cpumask/type definitions.

## Integration points
Platform CPU-discovery and affinity-mapping code uses this header while bootstrapping SMP topology. It complements the raw logical-map array from `asm/smp.h`.

## Risks
The linear search is simple but assumes the logical map has already been populated correctly. Incorrect MPIDR normalization or duplicate mappings would cause wrong CPU lookup. The hash metadata is declared here but interpreted elsewhere, so the structure contract must remain stable.

## Test/build signals
Validation comes from successful CPU discovery and affinity-based lookups during boot and hotplug. There are no internal assertions in the header.
