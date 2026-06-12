# Research: sources/linux/arch/m68k/kernel/dma.c

## Purpose
Provides m68k DMA cache-management hooks for coherent allocation and device synchronization, with alternate page-protection handling for 68040/68060 versus earlier MMUs.

## Important APIs/Data Structures
- Types: `enum dma_data_direction`
- Call surface: `cache_push`, `cache_clear`

## Control Flow
`arch_dma_prep_coherent()` pushes cache lines for newly allocated coherent pages when ColdFire is not configured. `pgprot_dmacoherent()` rewrites page-cache attributes based on CPU type, and `arch_sync_dma_for_device()` selects cache push or clear operations from the DMA direction enum.

## Dependencies
- Direct includes: `linux/dma-map-ops.h`, `linux/kernel.h`, `asm/cacheflush.h`

## Integration Points
It integrates with core kernel subsystems through the arch hooks or proc/init/build interfaces declared in this file.

## Risks
Wrong cache-mode bit selection causes hard-to-debug data corruption instead of immediate failures. Unsupported DMA directions only log a ratelimited error, so callers that misuse the API may continue with stale cache state.

## Test/Build Signals
Signals come from successful linkage of the arch DMA hooks and from runtime DMA correctness on real hardware or emulators. Cache-maintenance regressions usually appear as flaky device I/O rather than direct unit-test failures.
