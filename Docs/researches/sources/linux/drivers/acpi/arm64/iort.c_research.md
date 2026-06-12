# Research: sources/linux/drivers/acpi/arm64/iort.c

## Purpose
This is the main arm64 ACPI IORT implementation. It parses firmware-described I/O topology, translates device IDs to MSI or IOMMU domains, exposes DMA addressing limits, manages reserved-memory regions, and instantiates platform devices for SMMU/SMMUv3/PMCG nodes.

## Important APIs/data structures
- `iort_table` is the retained ACPI IORT mapping used well beyond init.
- `struct iort_its_msi_chip` and `struct iort_fwnode` back runtime lookups from translation IDs or fwnodes to IORT nodes.
- Core translation helpers include `iort_scan_node()`, `iort_node_map_id()`, `iort_node_map_platform_id()`, and `iort_find_dev_node()`.
- Exported runtime APIs include MSI translation helpers, IOMMU configuration/reserved-region helpers, and `iort_dma_get_ranges()`.
- `struct iort_dev_config` plus `iort_add_platform_device()` define the platform-device creation path for IORT-described SMMU-class devices.

## Control flow
- `acpi_iort_init()` fetches `ACPI_SIG_IORT`, retains the mapping, and calls `iort_init_platform_devices()`.
- The platform-device init walk iterates all IORT nodes, optionally enables PCI ACS when RC-to-SMMU mappings are found, allocates fwnodes for supported device types, and registers platform devices with resources, DMA configuration, and optional platform data.
- Runtime translation paths locate the relevant device node, walk one or more mapping levels, and resolve either MSI ITS domains, IOMMU stream IDs, or DMA addressing limits.
- Several helpers special-case firmware quirks: single-mapping semantics, off-by-one `id_count` overlaps, SMMUv3 special ID mapping indexes, and PMCG model-specific resources.

## Dependencies
- Depends on ACPI IORT structures, fwnodes, IRQ domains, PCI enumeration, IOMMU APIs, DMA configuration helpers, ACPI platform matching, and platform-device registration.

## Integration points
- Feeds MSI domain assignment for platform and PCI devices.
- Provides IOMMU stream-ID translation and reserved-region discovery to generic IOMMU code.
- Instantiates arm-smmu, arm-smmu-v3, and arm-smmu-v3-pmcg platform devices from firmware topology data.
- Supplies DMA range limits to `dma.c`.

## Risks
- This file is firmware-topology heavy; bad output references, wrong node lengths, or inconsistent mapping ranges can break interrupt routing, DMA setup, or IOMMU attachment.
- The code carries compatibility workarounds for ambiguous `id_count` semantics and old revision behavior, so subtle firmware bugs may still partially work rather than fail loudly.
- The retained `iort_table` mapping is a lifetime assumption shared with multiple runtime APIs.

## Test/build signals
- Successful init is mostly inferred from working SMMU/PMCG platform devices, correct MSI domain assignment, and proper DMA/IOMMU setup.
- Runtime signals include warnings for bad mappings, missing memory limits, impossible node references, and device-registration failures.
