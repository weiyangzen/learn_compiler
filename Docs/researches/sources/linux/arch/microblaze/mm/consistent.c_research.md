# Research: sources/linux/arch/microblaze/mm/consistent.c

## Purpose
Provides the MicroBlaze coherent-DMA page preparation hook.

## Important APIs/Data Structures
Defines `arch_dma_prep_coherent(struct page *page, size_t size)`.

## Control Flow
The function converts the supplied page to a physical address and flushes the D-cache across the requested size before the page is used for coherent DMA.

## Dependencies
Depends on `page_to_phys()` and cacheflush support.

## Integration Points
Used by the generic DMA coherent allocation/preparation path.

## Risks
Correctness depends on the physical-address interpretation matching the cache maintenance backend.

## Test/Build Signals
Build signal is inclusion in the MM object list. Runtime signal is coherent DMA memory behaving as expected.
