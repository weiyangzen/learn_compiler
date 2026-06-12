# Research: sources/linux/arch/sh/kernel/dma-coherent.c

## Purpose
Minimal SH architecture hooks for DMA-coherent memory preparation and device synchronization.

## Important APIs/Data Structures
- Key functions: `arch_dma_prep_coherent()`, `arch_sync_dma_for_device()`

## Control Flow
arch_dma_prep_coherent() invalidates caches on a page before it is exposed as coherent DMA memory, while arch_sync_dma_for_device() performs a write-back over a physical range before device access.

## Dependencies
- Included headers indicate dependencies on `linux/mm.h`, `linux/dma-map-ops.h`, `asm/cacheflush.h`, `asm/addrspace.h`.

## Integration Points
Called by the generic DMA-mapping layer through arch hooks defined in dma-map-ops and implemented with SH cache maintenance helpers.

## Risks
These hooks are short but correctness-critical. Missing or wrong cache maintenance leads to silent DMA data corruption that can be very hard to trace back to architecture code.

## Test/Build Signals
- Build signals are successful linkage with DMA map ops and cacheflush helpers. Runtime signals are coherent device transfers without stale-cache symptoms when drivers allocate or synchronize DMA buffers.
