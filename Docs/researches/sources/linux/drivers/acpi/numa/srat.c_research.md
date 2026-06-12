# Research: sources/linux/drivers/acpi/numa/srat.c

## Purpose
`srat.c` is the core ACPI NUMA topology parser. It converts SRAT, SLIT, and selected CEDT CFMWS information into Linux node/PXM mappings, NUMA memory blocks, node-distance information, and generic-initiator node state.

## Important APIs/Data Structures
The foundational data structures are the global `pxm_to_node_map`, `node_to_pxm_map`, `nodes_found_map`, and the `last_real_pxm` tracker used to distinguish firmware-backed nodes from synthetic CXL window nodes.

Key exported APIs are `pxm_to_node()`, `node_to_pxm()`, `acpi_map_pxm_to_node()`, `acpi_node_backed_by_real_pxm()`, and `acpi_get_node()`.

Important parsing helpers include `acpi_parse_memory_affinity()`, `acpi_parse_processor_affinity()`, `acpi_parse_x2apic_affinity()`, `acpi_parse_gicc_affinity()`, `acpi_parse_gi_affinity()`, `acpi_parse_rintc_affinity()`, `acpi_parse_slit()`, `acpi_parse_cfmws()`, and the top-level `acpi_numa_init()`.

## Control Flow
Initialization starts in `acpi_numa_init()`. It first parses the SRAT header to discover the revision, then uses `acpi_table_parse_entries_array()` to process processor-affinity-style entries through architecture hooks and generic-initiator handling.

It separately parses SRAT memory-affinity entries through `acpi_parse_memory_affinity()`, which:
- validates the structure length and enabled flag
- translates PXM to a Linux node, allocating new nodes on demand
- adds the memory range to NUMA memblk state
- marks hotpluggable ranges when configured
- records non-volatile and hotplug information in logs

After SRAT, it parses the SLIT table with `acpi_parse_slit()` to set inter-node distances, but only if the table passes a sanity check requiring local distance to be smaller than remote distance.

Finally, if CXL ACPI support is enabled, it parses CFMWS entries to synthesize reserved-memory NUMA nodes for CXL windows not already covered by SRAT. These nodes consume “fake” PXMs above the highest firmware PXM.

Helper APIs like `acpi_get_node()` walk up the ACPI namespace looking for `_PXM` and then use the global maps to convert that value into a Linux node ID.

## Dependencies
The file depends on ACPI table parsing, generic NUMA infrastructure, memblock/numa_memblks, architecture-specific processor-affinity hooks, optional NUMA emulation, and optional CXL ACPI parsing.

It is also a dependency for `hmat.c`, which uses its PXM/node conversion helpers.

## Integration Points
This file is the canonical ACPI-to-NUMA mapping layer for the directory. It provides the PXM/node conversions that other ACPI drivers use and sets up the memory topology that later HMAT, CXL, and generic NUMA policy code consume.

It also marks generic-initiator nodes and provides `acpi_get_node()` for device-level topology lookups elsewhere in the ACPI subsystem.

## Risks
Bad firmware is a primary risk. The file contains explicit “bad SRAT” fallback behavior that disables SRAT parsing rather than partly trusting inconsistent topology data.

The node/PXM mapping tables are globally shared and finite. Excess proximity domains or malformed overlaps can exhaust or distort the mapping.

CFMWS synthesis adds complexity by creating “fake” PXMs. Consumers must not assume every node is backed by a real SRAT PXM, which is why `acpi_node_backed_by_real_pxm()` exists.

## Test/Build Signals
The file exports several symbols and has extensive boot logging, making early boot output the practical validation mechanism.

Successful NUMA node creation, memblk population, SLIT distances, and device `_PXM` to node resolution are the main runtime signals. The `srat_disabled()` and `bad_srat()` paths make failure modes explicit rather than silent.
