# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-dma.h

## Purpose
This header declares the IPU6 DMA/MMU mapping interface used by core, firmware, and ISYS code. It abstracts allocation and scatter-gather mapping into IPU6 IOVA space.

## Important APIs/data structures
`struct ipu6_dma_mapping` combines an IPU6 MMU info pointer with a Linux IOVA domain. The header declares single-buffer sync, SG sync, SG-table sync, alloc/free, mmap, SG map/unmap, and SG-table map/unmap functions.

## Control flow
No executable flow lives here. Callers allocate or map memory before passing addresses to IPU6 firmware/hardware, flush caches before device use, and unmap/free with the corresponding function when done.

## Dependencies
It includes Linux IOVA, scatterlist, and type headers plus `ipu6-bus.h`. It forward-declares `struct ipu6_mmu_info` and uses `struct vm_area_struct`, `enum dma_data_direction`, and `gfp_t` through including contexts.

## Integration points
The header is consumed by CPD, buttress, firmware communication, and likely video queue code. Its functions are exported in the `INTEL_IPU6` namespace by `ipu6-dma.c`.

## Risks
The API requires strict pairing of map/unmap and alloc/free calls. Callers must pass the same size and attributes used at allocation, and SG callers must understand that SG DMA addresses are rewritten to IPU6 IOVAs until unmapped.

## Test/build signals
Compile-time signals include all IPU6 modules resolving these declarations. Runtime signals are successful firmware memory setup and clean unmap/free paths with no DMA mapping warnings.
