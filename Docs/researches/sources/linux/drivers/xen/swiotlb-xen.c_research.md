# Research: sources/linux/drivers/xen/swiotlb-xen.c

## Purpose
This file supplies Xen-aware DMA mapping operations for guests whose pseudo-physical memory is not necessarily machine-contiguous. It uses SWIOTLB bounce buffers and Xen PFN/BFN translation so device DMA sees addresses that are both bus-valid and contiguous when required.

## Important APIs and Data Structures
The exported object is `xen_swiotlb_dma_ops`. Key helpers translate between Linux physical, Xen bus, and DMA addresses: `xen_phys_to_bus()`, `xen_phys_to_dma()`, `xen_bus_to_phys()`, and `xen_dma_to_phys()`. Mapping paths include `xen_swiotlb_map_phys()`, `unmap_phys()`, scatter-gather map/unmap, sync-for-cpu/device routines, and x86 coherent allocation/free helpers. `xen_swiotlb_fixup()` makes the initial IOTLB contiguous on x86.

## Control Flow
Streaming map first converts the physical address to a Xen DMA address and accepts it if the device can reach it, no forced bounce is required, and the range does not straddle discontiguous Xen pages. Otherwise it allocates a SWIOTLB bounce slot, converts that bounce physical address to a Xen DMA address, validates DMA capability, and performs cache synchronization. Unmap and sync paths translate DMA addresses back through Xen bus mappings, find the SWIOTLB pool only for local pages, perform cache sync, and release bounce slots. Coherent x86 allocation may ask Xen to create a contiguous region and marks pages as Xen-remapped.

## Dependencies
The file depends on SWIOTLB core APIs, DMA map ops, arch cache sync hooks, Xen page translation helpers, Xen contiguous-region hypercalls, device DMA masks, tracepoints, and x86-specific page remapping when built on x86.

## Integration Points
The DMA subsystem installs or references `xen_swiotlb_dma_ops` for Xen devices and passthrough scenarios. PCI and platform device drivers interact through generic DMA APIs while this layer hides Xen BFN/MFN discontinuity. `xen_arch_need_swiotlb()` allows architecture-specific bounce decisions.

## Risks
Wrong PFN/BFN translation or pool lookup can return unusable DMA addresses or free the wrong bounce slot. Boundary and alignment checks are essential for devices needing physically contiguous DMA. Non-coherent devices require precise sync ordering. Coherent allocation failure paths must destroy Xen contiguous regions only when created and must not free pages still marked remapped.

## Test and Build Signals
Build coverage requires Xen SWIOTLB and DMA mapping support, with extra x86 coverage for coherent allocation and fixup. Runtime signals include successful DMA for passthrough devices above/below 4 GiB masks, expected `swiotlb_bounced` traces for bounced mappings, no DMA mask overflow warnings, clean scatter-gather rollback on partial map failure, and stable operation on non-coherent devices.
