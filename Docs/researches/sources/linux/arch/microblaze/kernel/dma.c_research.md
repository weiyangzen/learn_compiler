# Research: sources/linux/arch/microblaze/kernel/dma.c

## Purpose
Supplies the architecture-specific cache maintenance hooks used by direct DMA mappings on MicroBlaze.

## Important APIs/Data Structures
Implements `arch_sync_dma_for_device()` and `arch_sync_dma_for_cpu()`, both backed by the private `__dma_sync()` helper. The relevant external API is `enum dma_data_direction`.

## Control Flow
`__dma_sync()` switches on DMA direction. `DMA_TO_DEVICE` and `DMA_BIDIRECTIONAL` flush D-cache over the physical range; `DMA_FROM_DEVICE` invalidates the range; any other direction triggers `BUG()`. The public arch hooks simply delegate.

## Dependencies
Depends on `asm/cacheflush.h` and the generic DMA mapping interfaces.

## Integration Points
Used by the generic DMA API for devices on directly mapped buses. It relies on the cache backend selected in `cache.c`.

## Risks
The code operates on physical addresses and assumes the chosen cache ops are correct for the CPU. Invalid DMA direction values are treated as kernel bugs and crash via `BUG()`.

## Test/Build Signals
Build signal is inclusion in the architecture kernel objects. Runtime signal is indirect: DMA correctness depends on these flush/invalidate calls.
