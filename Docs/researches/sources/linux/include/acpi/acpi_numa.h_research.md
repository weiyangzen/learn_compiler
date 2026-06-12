# Research: sources/linux/include/acpi/acpi_numa.h

## Purpose
`acpi_numa.h` declares Linux ACPI NUMA mapping helpers for translating ACPI proximity domains to Linux NUMA node IDs, handling SRAT state, and disabling SRAT/HMAT parsing when invalid or unsupported.

## Important APIs/data structures
Important macros and APIs include `MAX_PXM_DOMAINS`, `pxm_to_node()`, `node_to_pxm()`, `acpi_map_pxm_to_node()`, `acpi_srat_revision`, `disable_srat()`, `fix_pxm_node_maps()`, `bad_srat()`, `srat_disabled()`, and `disable_hmat()`. There are no local structs.

## Control flow
When `CONFIG_ACPI_NUMA` is enabled, SRAT parsing and NUMA setup use proximity-domain mappings and can mark SRAT invalid through `bad_srat()` or `disable_srat()`. After parsing, `fix_pxm_node_maps()` reconciles mappings up to a maximum node ID. When NUMA or HMAT support is disabled, the inline stubs return neutral values or do nothing.

## Dependencies
The header depends on `CONFIG_ACPI_NUMA`, `CONFIG_ACPI_HMAT`, and `linux/numa.h` for `MAX_NUMNODES`. It is tied to ACPI SRAT/HMAT parsing code outside the listed file.

## Integration points
The integration surface is ACPI NUMA initialization, memory affinity, CPU proximity mapping, and HMAT disable handling. Architecture and memory-management code use the PXM-to-node mapping to attach ACPI-described locality to Linux NUMA nodes.

## Risks
Incorrect PXM mappings can place CPUs or memory on wrong NUMA nodes, affecting scheduling and memory allocation. The `MAX_PXM_DOMAINS` fallback to 256 preserves old 8-bit PXM behavior but must scale when `MAX_NUMNODES` is larger. Disabled stubs returning zero can mask accidental use in non-NUMA builds.

## Test/build signals
Build coverage should include ACPI NUMA and HMAT enabled/disabled combinations. Runtime signals include correct SRAT revision capture, stable `pxm_to_node()`/`node_to_pxm()` round-trips, expected SRAT rejection on bad firmware data, and correct boot NUMA topology.
