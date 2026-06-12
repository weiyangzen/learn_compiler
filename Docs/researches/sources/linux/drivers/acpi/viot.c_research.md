# Research: sources/linux/drivers/acpi/viot.c

## Purpose
This file parses the ACPI VIOT table and translates its endpoint-to-IOMMU topology into runtime data used during DMA configuration. Its job is to let the kernel associate PCI or MMIO endpoints with para-virtual IOMMUs early enough that driver probing can either configure DMA correctly or defer until the IOMMU exists.

## Important APIs/Data Structures
- `struct viot_iommu` stores a VIOT node offset, resolved `fwnode`, and list linkage.
- `struct viot_endpoint` stores either a PCI segment/BDF range or an MMIO base address, plus an endpoint ID and associated `viot_iommu`.
- `acpi_viot_early_init()` checks only for table presence and requests PCI ACS when VIOT exists.
- `acpi_viot_init()` parses the table and populates `viot_iommus`, `viot_pci_ranges`, and `viot_mmio_endpoints`.
- `int viot_iommu_configure(struct device *dev)` is the runtime entry point called from DMA setup paths.

## Control Flow
Initialization starts with `acpi_get_table(ACPI_SIG_VIOT, ...)`. `acpi_viot_init()` walks `node_count` entries starting at `node_offset`, validating each with `viot_check_bounds()`. IOMMU nodes are resolved lazily by `viot_get_iommu()`, which turns VIOT references into `fwnode` handles for either PCI or MMIO-backed IOMMUs.

Non-IOMMU nodes become `viot_endpoint` records:
- PCI range nodes store segment/BDF ranges and a base endpoint ID.
- MMIO nodes store a single base address and endpoint ID.

At runtime, `viot_iommu_configure()` dispatches by device type:
- PCI devices iterate DMA aliases via `pci_for_each_dma_alias()` and match against stored PCI ranges.
- Platform devices match their first MMIO resource start address against stored MMIO endpoints.
- Matching calls `acpi_iommu_fwspec_init()` through `viot_dev_iommu_init()`, unless the device is the IOMMU itself.

## Dependencies
- ACPI table parsing and pointer arithmetic helpers.
- PCI enumeration and domain/BDF helpers.
- ACPI resource consumer lookup for MMIO IOMMUs.
- IOMMU core `acpi_iommu_fwspec_init()`.
- Platform bus resource lookup.

## Integration Points
- Early boot PCI setup uses `acpi_viot_early_init()` to request ACS before bus scan.
- Generic DMA configuration paths use `viot_iommu_configure()` to populate device IOMMU firmware specs.
- Virtio IOMMU support is assumed for successful endpoint configuration; otherwise configuration returns `-ENODEV`.

## Risks
- Table parsing is intentionally defensive, but malformed lengths or offsets still short-circuit initialization.
- If the VIOT references an IOMMU device that is not yet discoverable, the later DMA setup path can defer probing instead of silently misconfiguring DMA.
- MMIO endpoint matching is exact on base address and only inspects resource index 0.
- The code caches parsed topology globally and does not show teardown or duplicate-table handling beyond one init pass.

## Test/Build Signals
- `CONFIG_PCI` affects early ACS enable and PCI IOMMU resolution.
- Successful builds require ACPI VIOT and IOMMU headers plus `CONFIG_VIRTIO_IOMMU` for useful runtime results.
- Runtime validation comes from boot logs on VIOT-enabled guests and from successful DMA/IOMMU attachment or expected `-EPROBE_DEFER` behavior during probe ordering.
