# Research: sources/linux/drivers/iommu/sun50i-iommu.c

## Purpose
`sun50i-iommu.c` implements the Allwinner H6/H616 platform IOMMU driver. It manages a 32-bit two-level page table, hardware reset/clock/enable sequencing, permission encodings, TLB and page-walk cache invalidation, fault IRQ handling, and generic Linux IOMMU domain operations.

## Important APIs/Data Structures
- `struct sun50i_iommu` stores the core `iommu_device`, register lock, platform device, MMIO base, reset, clock, current domain, and L2 page-table slab cache.
- `struct sun50i_iommu_domain` wraps `iommu_domain`, a refcount for attached devices, the L1 directory table and DMA address, and the associated IOMMU.
- DTE/PTE helpers decode 4096 L1 entries and 256-entry L2 page tables, with 4 KiB pages and 32-bit addresses.
- `enum sun50i_iommu_aci` and `sun50i_mk_pte()` map Linux read/write protections to hardware authority-control index values.
- `sun50i_iommu_ops` exposes identity and paging domains, device grouping, OF xlate, probe device, attach, map/unmap, TLB sync, `iova_to_phys`, and free operations.

## Control Flow
Probe allocates the hardware object, creates an L2 page-table cache, maps registers, obtains IRQ, clock, and reset resources, registers the IOMMU with sysfs/core, and installs the IRQ handler. The platform driver is registered as a built-in probe driver for H6/H616 compatible strings.

Domain allocation creates a DMA32 L1 directory table, initializes a refcount, advertises only 4 KiB pages, and forces a 32-bit aperture. Attach increments the domain refcount, detaches any previous domain through identity attach, maps the L1 table for DMA, programs the TTB, configures prefetch, bypass, interrupts, authority-control registers, flushes all TLBs, enables auto-gating and the IOMMU, and records the domain. Identity attach decrements the old domain refcount and detaches/frees L2 tables when it reaches zero.

Map rejects physical addresses above 4 GiB, allocates an L2 table on demand using the page-table cache, installs a DTE with compare/exchange race handling, checks for existing PTEs, writes one PTE, flushes the table entry, and reports the mapped size. Unmap clears one valid PTE and flushes it. `iova_to_phys` walks DTE/PTE state and combines page offset.

TLB sync paths either zap a range by programming TLB and page-cache invalidation registers around boundary addresses or flush all TLBs. IRQ handling reads global and per-level status, classifies invalid L1/L2 page faults or permission faults, reports to the IOMMU core, zaps the faulting range, clears interrupts, and resets affected masters.

## Dependencies
The driver depends on platform devices, OF matching, clocks, reset controls, DMA mapping, kmem caches, `iommu-pages.h`, IRQs, MMIO polling, runtime types, and generic IOMMU APIs.

## Integration Points
Consumer devices connect through OF xlate, which stores the IOMMU pointer and adds the master ID to the fwspec. The IOMMU core calls the domain ops. The hardware integrates through reset, clock, interrupt, and register resources described in DT.

## Risks
The hardware and driver only support 32-bit IOVA/PA translation. The refcount starts at one and is incremented on attach, so attach/detach lifetime must remain consistent to avoid leaks or premature detach. L2 table allocation relies on physical and DMA addresses matching and warns if they differ. Fault handling resets masters after clearing interrupts, which may disrupt active clients. Unmap frees PTEs but L2 table cleanup occurs on domain detach, not after individual tables become empty.

## Test/Build Signals
Build signal is successful built-in platform-driver compilation. Runtime signals include successful cache creation, IRQ request, reset/clock enable, full TLB flush without timeout, and absence of page-table DMA warnings. Functional tests should cover H6 and H616 compatibles, attach/detach/identity transition, mapping above 4 GiB rejection, permission faults for read/write/none ACIs, invalid L1/L2 faults, TLB range flush timing, and suspend-like disable/enable sequences through domain changes.
