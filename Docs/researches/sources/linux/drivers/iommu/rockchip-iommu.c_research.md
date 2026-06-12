# Research: sources/linux/drivers/iommu/rockchip-iommu.c

## Purpose
`rockchip-iommu.c` implements the Rockchip platform IOMMU driver for rk32xx-style and rk3568-style hardware. It manages two-level page tables, hardware enable/disable and stall commands, TLB shootdowns, IRQ fault handling, runtime PM, and Linux IOMMU domain operations.

## Important APIs/Data Structures
- `struct rk_iommu_domain` owns the page directory table, DMA address, domain lock, attached-IOMMU list, DMA device, and generic `iommu_domain`.
- `struct rk_iommu` represents one platform IOMMU block with one or more MMIO bases, IRQs, clocks, runtime domain state, and `struct iommu_device`.
- `struct rk_iommu_ops` abstracts hardware v1/v2 differences: DTE/PTE address extraction, descriptor construction, DMA mask, and allocation flags.
- `struct rk_iommudata` stores the consumer device link and hardware pointer in `dev_iommu_priv`.
- `rk_iommu_ops` exposes identity and paging domains, device probe/release, OF translation, grouping, and map/unmap/iova-to-phys/free domain ops.

## Control Flow
Probe allocates an `rk_iommu`, initializes it in identity mode, selects per-compatible ops, maps all memory resources as MMU instances, obtains optional clocks, enables runtime PM, requests shared IRQs, sets the DMA mask, and registers the IOMMU device with sysfs and the IOMMU core.

OF xlate stores the platform IOMMU pointer in the consumer device. Device probe creates a runtime PM device link from the consumer to the IOMMU. Paging-domain allocation creates a 4 KiB directory table, maps it for DMA, sets a 32-bit forced aperture, and advertises mapping sizes from 4 KiB up to one page table's span. Attach first detaches from identity, links the IOMMU into the domain list, and enables hardware if runtime-active. Identity attach removes the hardware from its current domain and disables paging if powered.

Mapping allocates an L2 page table on demand, writes a DTE, flushes table cachelines, populates PTEs with read/write permission bits, and zaps first/last IOVA cachelines to avoid stale DTE/PTE cache entries. Unmap invalidates present PTEs, flushes those cachelines, and queues IOTLB gather information through the IOMMU core. `iova_to_phys` walks DTE and PTE entries under the domain table lock.

IRQ handling checks active runtime PM state, enables clocks, scans each MMU base for page fault or bus error status, logs fault IOVA and direction, reports faults to the attached domain unless identity, zaps cache, marks page fault done, clears interrupts, and drops clocks/runtime PM references.

## Dependencies
The driver depends on platform devices, OF matching, runtime PM, clk bulk APIs, DMA mapping, `iommu-pages.h`, Linux IOMMU core, MMIO polling, IRQs, and Rockchip DT bindings with `"rockchip,iommu"` or `"rockchip,rk3568-iommu"`.

## Integration Points
Consumer devices connect through OF xlate and `dev_iommu_priv`. Runtime PM ordering is enforced through `device_link_add()`. The IOMMU core calls domain ops for mapping and attach. Hardware variant integration is through `of_device_get_match_data()` and the shared `rk_ops` pointer, which assumes all IOMMUs in the SoC use the same descriptor format.

## Risks
The global `rk_ops` rejects mixed hardware versions in one SoC. Page-table DMA unmap in domain free uses physical addresses derived from descriptors, so descriptor conversion must be correct for v1/v2. Runtime PM state gates TLB shootdowns; powered-off IOMMUs depend on full re-enable flushing. Fault handling always clears the fault after reporting, regardless of handler response. `rockchip,disable-mmu-reset` can skip force reset and may expose stale hardware state if platform data is wrong.

## Test/Build Signals
Build signals include successful compilation with both v1 and v2 descriptor helpers. Runtime signals include probe registration, clock preparation, IRQ request success, runtime resume enabling paging, page-fault logs, and clean suspend/resume. Functional tests should cover attach/detach, 4 KiB through 4 MiB mappings, v1 32-bit and v2 40-bit physical addresses, bus error/page fault IRQs, powered and unpowered TLB invalidation, and DMA mask setup.
