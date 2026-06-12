# Research: sources/linux/arch/powerpc/platforms/ps3/mm.c

## Purpose
This file manages the PS3 guest physical-to-LPAR address model and the platform DMA mapping strategies. It creates and selects the hypervisor virtual address space, discovers or allocates high memory, and implements both system-bus and IOC0 DMA-region operations.

## Important APIs/Data Structures
- `struct map` holds total memory, the LV1 virtual address space id, HTAB size, and the low/high memory regions.
- `struct mem_region` represents one real or high-memory region.
- `struct dma_chunk` is the bookkeeping node for one mapped DMA span.
- `ps3_mm_vas_create()`, `ps3_mm_vas_destroy()`, `ps3_mm_init()`, and `ps3_mm_shutdown()` are the platform address-space lifecycle hooks.
- `ps3_dma_region_init()`, `ps3_dma_region_create()`, `ps3_dma_map()`, and `ps3_dma_unmap()` are the exported DMA helpers.

## Control Flow
Boot memory setup begins in `ps3_mm_init()`. It reads base memory information from the repository, optionally recovers a previously allocated high-memory region from repository metadata, or allocates one with `ps3_mm_region_create()`. If high memory exists, it is added to memblock and the effective total memory is corrected.

`ps3_mm_vas_create()` then queries LV1 address-region capabilities, constructs a virtual address space with the configured HTAB size and page-size tuple, selects it, and returns the final HTAB size. Shutdown paths reverse this with `ps3_mm_shutdown()` and `ps3_mm_vas_destroy()`.

DMA support is split by device type and configuration. System-bus devices either use a dynamic chunk-based mapper (`USE_DYNAMIC_DMA`) or a pre-mapped linear region; IOC0 devices use IO segments and explicit IOPTE installation. Mapping and unmapping track active spans in a list of `dma_chunk` records keyed by bus or LPAR address, and many operations fall back to `BUG()` on impossible overlap or teardown cases.

## Dependencies
- PS3 repository memory metadata and LV1 memory/DMA/IO-segment hypercalls.
- Generic DMA API for device masks.
- Memblock and architecture setup infrastructure.

## Integration Points
- `htab.c` depends on this file for VAS lifecycle and physical-to-LPAR translation.
- `device-init.c` and system-bus drivers use the exported DMA-region helpers.
- The repository write stubs in `platform.h` affect whether high-memory metadata can be persisted.

## Risks
- The code assumes a single high-memory region and hardcodes several page-size and alignment rules.
- The DMA chunk manager is intentionally simple and contains multiple `BUG()` paths for overlap patterns it does not support.
- Dynamic and linear DMA paths behave differently enough that testing one does not strongly validate the other.

## Test/Build Signals
- `CONFIG_PS3_DYNAMIC_DMA` selects between two fundamentally different DMA implementations.
- `CONFIG_PS3_HTAB_SIZE` is checked with `BUILD_BUG_ON`.
- Several functions are exported, showing this file is infrastructure for multiple PS3 drivers rather than a private helper.
