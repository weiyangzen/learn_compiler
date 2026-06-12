# Research: sources/linux/drivers/acpi/riscv/rimt.c

## Purpose
This file implements RISC-V IOMMU discovery and device-to-IOMMU translation using the ACPI RIMT table. It associates RIMT nodes with firmware nodes, walks ID mapping graphs, and initializes `iommu_fwspec` for PCI and platform devices.

## Important APIs/Data Structures
- `struct rimt_fwnode` links one RIMT node to the `fwnode` used by the IOMMU subsystem.
- `rimt_table` caches the mapped RIMT table for runtime use.
- `rimt_iommu_register()` lets IOMMU drivers register their device so later consumers can find the correct `fwnode`.
- `rimt_iommu_configure_id()` is the main consumer-side setup entry point.
- Mapping helpers include `rimt_scan_node()`, `rimt_node_get_id()`, `rimt_node_map_id()`, `rimt_node_map_platform_id()`, and `rimt_iommu_xlate()`.

## Control Flow
- Early init caches the RIMT table if present and otherwise stays silent on `AE_NOT_FOUND`.
- IOMMU drivers call `rimt_iommu_register()`, which finds the matching RIMT IOMMU node by PCI BDF, platform MMIO resource, or ACPI pathname, then stores a `fwnode` association.
- Device configuration later finds the relevant root-complex or platform-device RIMT node, walks its ID mapping chain until an IOMMU node is reached, and initializes the device’s IOMMU fwspec using the registered IOMMU `fwnode`.
- PCI devices iterate DMA aliases and optionally set `IOMMU_FWSPEC_PCI_RC_ATS` when the root complex advertises ATS support.

## Dependencies
- Depends on ACPI RIMT table definitions, generic IOMMU APIs, PCI alias walking, platform-device resources, and ACPI pathname queries.
- Uses static `fwnode` allocation for PCI IOMMU devices lacking an existing `fwnode`.

## Integration Points
- This file is the ACPI-side glue between RISC-V firmware RIMT descriptions and Linux IOMMU drivers/consumers.
- `init.c` enables it conditionally through `CONFIG_ACPI_RIMT`, while actual device drivers call `rimt_iommu_register()` and `rimt_iommu_configure_id()`.

## Risks
- ID mapping logic is table-driven and recursive by iteration; malformed `dest_offset` or missing mappings can leave devices untranslated or mapped with unchanged IDs.
- Registration order matters: if a consumer is configured before its IOMMU driver registers, the code returns `-EPROBE_DEFER`.
- The file intentionally keeps the table permanently mapped, so any future teardown assumptions must account for that lifetime.

## Test/Build Signals
- Built only when `CONFIG_ACPI_RIMT` is enabled.
- Good coverage includes PCI IOMMUs, platform IOMMUs, alias-heavy PCI devices, ATS-capable root complexes, and firmware with broken or missing ID maps.
