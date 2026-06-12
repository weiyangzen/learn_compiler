# Research: sources/linux/drivers/staging/media/ipu3/ipu3-mmu.h

## Purpose

`ipu3-mmu.h` declares the public IPU3 MMU interface and the page size/geometry contract used by the DMA mapping layer. It hides the page-table implementation behind `struct imgu_mmu_info`.

## Important APIs/Data Structures

- `IPU3_PAGE_SHIFT` is 12 and `IPU3_PAGE_SIZE` is 4096 bytes.
- `struct imgu_mmu_info` exposes `aperture_start` and `aperture_end` for IOVA-domain setup.
- Lifecycle APIs are `imgu_mmu_init()`, `imgu_mmu_exit()`, `imgu_mmu_suspend()`, and `imgu_mmu_resume()`.
- Mapping APIs are `imgu_mmu_map()`, `imgu_mmu_unmap()`, and `imgu_mmu_map_sg()`.

## Control Flow

The header defines the expected external sequence: initialize the MMU with a device and MMIO base, map/unmap IOVA ranges while the device is active, suspend/resume around power transitions, and exit after all mappings are gone.

## Dependencies

The header uses `dma_addr_t`, `phys_addr_t`, `size_t`, `void __iomem`, and forward declarations for `struct device` and `struct scatterlist`. Including code must provide normal kernel type definitions.

## Integration Points

`ipu3-dmamap.c` consumes this API to back CSS DMA maps with IPU3 page-table entries. Device probe and remove code outside this subset are expected to call MMU init/exit and store the returned geometry in `struct imgu_device`.

## Risks

The API exposes only geometry and raw map/unmap functions; it does not track IOVA ownership. Callers must allocate non-overlapping IOVA ranges and obey page alignment. Suspend/resume must be ordered with CSS hardware access to avoid device memory references while the CIO gate is halted or page-table registers are stale.

## Test/Build Signals

Compile success with `ipu3-dmamap.c` verifies the interface. Runtime signals include successful IOVA domain initialization from the aperture, successful aligned map/unmap operations, and clean suspend/resume without DMA faults.
