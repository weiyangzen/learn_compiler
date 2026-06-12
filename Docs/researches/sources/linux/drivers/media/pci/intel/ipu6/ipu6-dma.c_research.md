# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-dma.c

## Purpose
This file implements IPU6 DMA allocation, mapping, cache synchronization, user mmap support, and scatter-gather mapping on top of PCI DMA and the IPU6 MMU IOVA aperture. It gives IPU firmware and hardware a device-visible IOVA while preserving host CPU virtual mappings.

## Important APIs/data structures
Public APIs are `ipu6_dma_alloc()`, `ipu6_dma_free()`, `ipu6_dma_mmap()`, `ipu6_dma_map_sg()`, `ipu6_dma_unmap_sg()`, `ipu6_dma_map_sgtable()`, `ipu6_dma_unmap_sgtable()`, and cache sync helpers. Internal `struct vm_info` tracks allocated pages, IPU6 IOVA, CPU virtual address, and size on `mmu->vma_list`. The code uses IOVA domains from `struct ipu6_dma_mapping` and mapping callbacks from the IPU6 MMU layer.

## Control flow
Allocation reserves IOVA space, allocates zeroed pages, maps each page for PCI DMA, maps those PCI DMA addresses into the IPU6 MMU, vmaps the pages for CPU access, records `vm_info`, and returns the CPU pointer plus IPU6 IOVA. Free reverses that by finding the IOVA/vm_info, removing the CPU mapping, unmapping PCI DMA and IPU6 MMU entries, freeing pages, invalidating TLB, freeing IOVA, and freeing metadata. Scatter-gather mapping validates zero offsets, allocates a contiguous IOVA range, maps each SG DMA address into IPU6 MMU, then overwrites SG DMA addresses with IPU6 IOVAs; unmap restores PCI DMA addresses before unmapping the IPU6 MMU range.

## Dependencies
It depends on Linux cache flush, DMA mapping, IOVA, pages/mm, vmalloc, scatterlists, slab allocation, and local IPU6 bus/MMU headers. It assumes `sys->mmu`, `mmu->dmap`, and MMU map/unmap/tlb callbacks are initialized by other IPU6 code.

## Integration points
CPD package directories, firmware communication queues, ISYS buffers, and firmware image mapping all use this layer for IPU6-visible memory. Buttress firmware image mapping first maps firmware pages through PCI DMA, then calls the SG table functions here to produce IPU6 IOVAs.

## Risks
The code mutates `sg_dma_address()` to IPU6 IOVAs and later restores PCI DMA addresses, so callers must use the paired unmap path. Nonzero SG offsets are unsupported. Cache coherency relies on explicit `clflush_cache_range()` unless callers use skip-sync attributes. A visible source issue is a duplicated unreachable `return;` in `ipu6_dma_free()` after `WARN_ON(!info)`, which is harmless for execution but should be cleaned if this code is maintained. Error paths must keep PCI DMA, IPU6 MMU mappings, IOVA allocation, and page ownership synchronized.

## Test/build signals
Build signals are successful linkage with `ipu6-mmu` and IOVA APIs selected by Kconfig. Runtime signals include firmware queue allocation, CPD package-directory allocation, SG firmware image mapping/unmapping, mmap of allocated buffers, and absence of DMA mapping or TLB-related warnings under streaming.
