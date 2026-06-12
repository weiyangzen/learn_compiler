# Research: sources/linux/arch/arm64/kernel/acpi_numa.c

## Purpose
- Maps ARM64 CPUs to NUMA nodes using ACPI SRAT GICC affinity entries.

## Important APIs/data structures
- `acpi_numa_get_nid()` returns the early node ID recorded for a CPU.
- `acpi_map_cpus_to_nodes()` parses SRAT GICC affinity entries with `acpi_parse_gicc_pxm()`.
- `acpi_numa_gicc_affinity_init()` validates GICC affinity entries, maps proximity domains to nodes, and marks parsed nodes.

## Control flow
- During NUMA initialization, the code parses SRAT entries, skips disabled or non-present CPUs, maps ACPI processor UIDs to logical CPUs, and records `cpu -> node` associations in `acpi_early_node_map`.
- The init helper also validates entry lengths and proximity-domain capacity before marking nodes as parsed.

## Dependencies
- Depends on ACPI SRAT parsing, memblock or NUMA helpers, topology support, and `get_cpu_for_acpi_id()` from the ARM64 ACPI code.

## Integration points
- Feeds the ARM64 NUMA setup path before later CPU-topology and scheduler policies consume the resulting node mappings.

## Risks
- Incorrect ACPI UID to logical CPU mapping silently assigns CPUs to the wrong NUMA node.
- Bad SRAT handling is usually firmware-driven, so the code has to reject malformed lengths and oversized domain counts early.

## Test/build signals
- Boot-time `ACPI: NUMA:` log lines mapping PXM to MPIDR and node IDs are the clearest runtime signals.
