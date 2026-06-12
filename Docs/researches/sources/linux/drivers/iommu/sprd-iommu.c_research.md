# Research: sources/linux/drivers/iommu/sprd-iommu.c

## Purpose
`sprd-iommu.c` implements the Unisoc/Sprd platform IOMMU driver. It supports two hardware register layouts, manages a simple 4 KiB-granularity linear page table over a 256 MiB aperture, configures default fault pages, and registers Linux IOMMU domain operations for a single-client IOMMU block.

## Important APIs/Data Structures
- `enum sprd_iommu_version` distinguishes `SPRD_IOMMU_EX` and `SPRD_IOMMU_VAU` register layouts.
- `struct sprd_iommu_device` stores the active domain, version, protect page VA/PA, MMIO base, backing device, `struct iommu_device`, and optional gate clock.
- `struct sprd_iommu_domain` stores the page-table lock, generic domain, coherent page-table VA/PA, and attached Sprd IOMMU device.
- `sprd_iommu_ops` provides domain allocation, device probe, grouping, OF xlate, map/unmap, sync, `iova_to_phys`, attach, and free operations.

## Control Flow
Probe maps the MMIO resource, allocates one coherent protect page used as the default translation target on faults, registers the IOMMU device with sysfs/core, enables an optional clock, reads and validates the hardware version, and stores the version in the device object.

OF xlate stores the platform IOMMU device in the consumer's `dev_iommu_priv`. Domain allocation creates a paging domain with one page size, forced aperture 0 through 256 MiB minus one, and an initialized page-table spinlock. Attach allocates the coherent page table on first use, stores the device-domain association, disables hardware, writes first PPN, first VPN, VPN range, default fault PPN registers, and re-enables hardware.

Map validates that a device is attached and that the IOVA range fits the aperture, then writes one page-table entry per 4 KiB page under lock. Unmap zeros the corresponding entries. `iotlb_sync_map` writes the hardware update register to flush/refresh translation buffers; `iotlb_sync` reuses the same update. `iova_to_phys` reads the PPN entry and combines it with the page offset.

## Dependencies
The driver depends on platform devices, OF platform lookup, DMA coherent allocation, optional clock APIs, MMIO accessors, generic IOMMU core, and module infrastructure. It includes regmap/syscon headers but does not use them in the current source body.

## Integration Points
Device integration is through the compatible string `"sprd,iommu-v1"` and OF xlate. The IOMMU core calls the `sprd_iommu_ops` callbacks. Hardware register programming differs by version, but the domain and map/unmap model is common.

## Risks
The driver assumes one Sprd IOMMU serves one client device only and stores a single active `sdev->dom`. Attach does not copy existing mappings into newly allocated tables beyond normal map operations, so users must follow IOMMU core ordering. There is no explicit map-time check for remapping an already populated PTE. Removal unregisters and frees resources, but does not call the clock-disable helper, so probe/remove clock lifetime should be reviewed against managed clock behavior. `iova_to_phys` assumes a page table exists and returns zero only for aperture warnings, not for unmapped PTEs that happen to be zero.

## Test/Build Signals
Build signal is module compilation with platform and IOMMU APIs. Runtime signals include successful version detection, sysfs/IOMMU registration, optional clock enable, coherent protect page allocation, and update-register writes after map/unmap. Functional tests should cover both EX and VAU register layouts, attach before map, aperture-bound rejection, multi-page map/unmap, sync behavior, default PPN programming, and module unload/remove cleanup.
