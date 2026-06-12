# Research: sources/linux/drivers/iommu/mtk_iommu_v1.c

## Purpose

This file implements the first-generation MediaTek MT2701 M4U IOMMU driver. Unlike the newer driver, this generation supports a single shared IOVA address space and uses a simple driver-managed page table instead of generic `io-pgtable` operations.

## Important APIs/Data Structures

- `struct mtk_iommu_v1_data` holds the device, MMIO base, IRQ, clock, protect page address, SMI larb state, ARM DMA mapping, active domain, suspend registers, and embedded `iommu_device`.
- `struct mtk_iommu_v1_domain` wraps the generic domain, coherent page-table virtual/physical addresses, page-table spinlock, and back-pointer to device data.
- `mtk_iommu_v1_ops` provides domain allocation, probe/finalize/release, generic grouping, identity domain, and map/unmap/iova-to-phys operations.
- `mt2701_m4u_to_larb()` and `mt2701_m4u_to_port()` convert fwspec IDs to larb and port values.

## Control Flow

Probe allocates device data, creates aligned protect memory for faults, maps registers, obtains IRQ and `bclk`, parses `mediatek,larbs`, records larb devices, initializes hardware, registers the IOMMU device, and creates a component master for larb binding.

Device probing manually parses each `iommus` phandle, initializes the fwspec, stores device private data, appends stream IDs, and creates one legacy ARM DMA mapping spanning 4GB if none exists. It validates that all IDs for a device use the same larb, adds a PM device link to that larb, and returns the IOMMU device. Probe-finalize attaches the legacy ARM DMA mapping to the device.

Attach accepts only the internally created mapping's domain. On first attach it allocates a 4MB coherent page table, writes its physical address to hardware, records the active domain, then enables relevant SMI larb MMU bits. Map writes valid non-secure 4KB descriptors directly into the page table under a spinlock, stops on pre-existing entries, records bytes mapped, and flushes the affected TLB range. Unmap zeros descriptors and flushes. Fault IRQ reads status, IOVA, PA, and larb/port ID, reports the fault as read-only because hardware cannot distinguish writes, clears the interrupt, and flushes all TLBs.

## Dependencies

The driver depends on platform/OF, component framework, MediaTek SMI larb support, ARM DMA-IOMMU legacy mapping helpers, clocks, IRQs, coherent DMA allocation, and direct MMIO register access.

## Integration Points

Device tree uses compatible `mediatek,mt2701-m4u`, `mediatek,larbs`, and M4U port IDs. The IOMMU core calls the registered ops; the ARM DMA mapping core supplies the domain used by real clients. SMI larb state is updated to enable or disable translation per port, and component binding synchronizes larb readiness.

## Risks

The single-domain design means all clients share one IOVA space. Page table management is hand-written and only supports 4KB pages, so map collision handling and bounds depend on the generic IOMMU caller. `mtk_iommu_v1_domain_free()` assumes `dom->data` is valid. Resume writes `data->m4u_dom->pgt_pa`, so suspend/resume before a domain exists would be unsafe unless system flow prevents it.

## Test/Build Signals

Build signals include MT2701 M4U, ARM DMA-IOMMU compatibility paths, SMI, and component support. Runtime signals include successful larb component binding, ARM DMA mapping attachment, correct 4KB map/unmap behavior, TLB flush completion, fault logs with larb/port IDs, and suspend/resume restoring the page-table base and interrupt registers.
