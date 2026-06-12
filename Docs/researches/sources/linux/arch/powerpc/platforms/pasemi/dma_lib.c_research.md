# Research: sources/linux/arch/powerpc/platforms/pasemi/dma_lib.c

## Purpose
Implements the shared PA Semi DMA library used by on-chip clients to allocate channels, descriptor rings, flags, functions, buffers, and mapped register windows. It is the core resource-management layer for the PA Semi DMA engine.

## Important APIs/Data Structures
Exports register accessors, channel/ring/buffer allocators such as `pasemi_dma_alloc_chan()`, `pasemi_dma_alloc_ring()`, `pasemi_dma_alloc_buf()`, flag/function allocators, and lifecycle routines like `pasemi_dma_start_chan()`, `pasemi_dma_stop_chan()`, and `pasemi_dma_init()`. Central state includes mapped register bases, `dma_status`, channel counts, base IRQ, and several bitmaps tracking free resources.

## Control Flow
Initialization locates and maps the IOB, DMA, and MAC resources from PCI/OF data, discovers channel counts and interrupt bases, waits for RX/TX common blocks to become idle, and marks the library initialized. Runtime callers then allocate channel objects and rings, start or stop channels through register writes, and use bitmap-backed helpers to manage scarce hardware flags and function slots.

## Dependencies
Depends on PA Semi DMA register definitions from `asm/pasemi_dma.h`, PCI and OF discovery, coherent DMA allocation, spinlocks, jiffies-based timeout handling, and platform-specific MMIO mapping. It also assumes the PA Semi SoC device IDs and register layout are stable.

## Integration Points
Serves as an exported support library for PA Semi on-chip clients rather than a standalone driver. It also interacts with the optional IOMMU setup, because DMA buffer allocation and register programming depend on the overall DMA addressing model selected by the platform.

## Risks
Resource accounting bugs in the channel/flag/function bitmaps can create hard-to-debug cross-device corruption because all users share one pool. The stop path’s bounded polling and initialization-time wait loops also mean DMA engine wedging can deadlock or time out early in boot.

## Test/Build Signals
Build signal is successful export of the DMA APIs and linkage against PCI/OF/DMA support. Runtime signal is successful DMA engine discovery, stable channel allocation/free cycles, and channels transitioning active/inactive without timeout errors.
