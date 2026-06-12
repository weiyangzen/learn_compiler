# Research: sources/linux/drivers/iommu/s390-iommu.c

## Purpose
`s390-iommu.c` implements the Linux IOMMU API for s390 PCI (`zpci`) devices. It builds and manages s390 DMA translation tables, registers IO address-translation anchors with zPCI firmware/hypervisor interfaces, supports blocking and optional identity domains, and provides IOTLB refresh operations.

## Important APIs/Data Structures
- `struct s390_domain` wraps `struct iommu_domain`, an RCU list of attached `zpci_dev` devices, counters, root DMA table, list lock, RCU free state, and origin table type.
- `dma_region_table_cache` and `dma_page_table_cache` allocate CPU-side region and page tables with zPCI-required size/alignment.
- Helper families calculate table indices, set table/page entry addresses, validate/invalidate entries, set protected bits, and walk/get RF/RS/RT/ST/PT tables.
- Public zPCI integration functions include `zpci_iommu_register_ioat()`, `zpci_get_iommu_ctrs()`, `zpci_init_iommu()`, and `zpci_destroy_iommu()`.
- `s390_iommu_ops` and `s390_iommu_rtr_ops` expose common IOMMU ops, with `s390_iommu_rtr_ops` also providing an identity domain for devices with real translation registration support.

## Control Flow
Subsystem init sets `iommu_dma_forcedac`, computes the aperture from `high_memory` and the `s390_iommu_aperture` boot parameter, and creates table caches. Device probe accepts PCI zPCI devices, validates DMA range, sets `shadow_on_flush` if the device supports TLB refresh, initializes the device domain lock, and starts the device in the blocking domain.

Paging-domain allocation creates a root table, chooses RTX/RSX/RFX origin type based on requested aperture and device-supported table modes, updates the device DMA end, configures a forced aperture, and initializes the attached-device RCU list. Attach first moves the device to the blocking domain, then registers the new IOAT with firmware/hypervisor using the root table physical address plus table-type flag. On success it updates `zdev->dma_table`, `zdev->s390_domain`, and the domain device list.

Mapping validates 4 KiB pages, aperture bounds, and alignment. It walks/allocates the translation tables down to PTEs, fills page-frame addresses, marks entries valid, and sets protection when `IOMMU_WRITE` is absent. Unmap walks the same tables atomically and invalidates PTEs, then adds the range to the IOTLB gather. Sync operations call `zpci_refresh_trans()` or `zpci_refresh_all()` for every attached zPCI device and update counters.

Blocking attach unregisters IOAT, removes the device from any paging-domain list, clears `zdev->dma_table`, and updates the active domain. Identity attach follows the same block-first safety pattern and registers a zero IOAT.

## Dependencies
The file depends on s390 zPCI internals from `<asm/pci_dma.h>`, generic IOMMU APIs, IOMMU helper APIs, RCU lists, PCI device helpers, and `dma-iommu.h`. Firmware/hypervisor operations are abstracted through `zpci_register_ioat()`, `zpci_unregister_ioat()`, and refresh helpers.

## Integration Points
zPCI core calls `zpci_init_iommu()` and `zpci_destroy_iommu()` per zPCI device. The IOMMU core receives either `s390_iommu_ops` or `s390_iommu_rtr_ops` depending on `zdev->rtr_avail`. Reserved-region reporting protects DMA addresses outside the zPCI usable aperture. Boot parameters `s390_iommu=` and `s390_iommu_aperture=` affect strictness warning and aperture sizing.

## Risks
IOAT registration errors are selectively suppressed for unavailable or removed devices, so attach may appear successful while hardware reset/removal handles final state later. Table walks allocate intermediate tables concurrently using `cmpxchg`; wrong entry type or validity handling can leak or misdirect tables. Only 4 KiB pages are supported. Flush behavior differs by device type and `tlb_refresh`, with ISM devices not advertising deferred flush. Domain free is RCU-delayed and warns if devices remain attached.

## Test/Build Signals
Build coverage is architecture-specific to s390 PCI support. Runtime signals include sysfs registration under `s390-iommu.<fid>`, successful IOAT registration, refresh counter increments, reserved-region reporting, and absence of zPCI CC errors. Functional validation should cover domain attach from blocking, map/unmap/sync for 4 KiB pages, aperture boot parameter values, RTX/RSX/RFX origin selection, identity-domain support when `rtr_avail`, and device reset/removal error paths.
