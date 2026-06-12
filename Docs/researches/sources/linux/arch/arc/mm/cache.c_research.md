# Research: sources/linux/arch/arc/mm/cache.c

## Purpose
Implements ARC cache management across L1 I/D caches, optional shared L2/SLC, DMA maintenance helpers, cacheflush syscall handling, and IO-coherency-unit initialization.

## Important APIs/Data Structures
- Cache geometry is tracked in `ic_info`, `dc_info`, and `slc_info`.
- Function pointers `_cache_line_loop_ic_fn`, `__dma_cache_wback_inv`, `__dma_cache_inv`, and `__dma_cache_wback` select runtime strategies.
- Key exported APIs include `dma_cache_*()`, `flush_icache_range()`, `__sync_icache_dcache()`, `flush_cache_all()`, `flush_dcache_page()`, `copy_user_highpage()`, `clear_user_page()`, and `arc_cache_init()`.

## Control Flow
- Boot-time decoding via `arc_cache_mumbojumbo()` and `arc_cache_init_master()` reads cache/SLC/IOC BCRs, validates kernel assumptions, selects cache-line loop functions, and configures DMA helpers.
- Runtime line and whole-cache operations route through `__cache_line_loop_v3()` or `__cache_line_loop_v4()` depending on MMU generation and aliasing model.
- DMA helpers chain L1 and optional SLC maintenance unless IOC coherence makes explicit cache operations unnecessary for a device.
- Instruction/data consistency flows use `__sync_icache_dcache()` and page-level wrappers, while the `cacheflush` syscall currently falls back to `flush_cache_all()`.

## Dependencies
- Depends heavily on ARC aux registers, MMU generation, PAE40 state, and cache configuration macros.
- Couples to DMA code (`dma.c`), TLB/MMU initialization (`tlb.c`), and high-level page-fault/MM paths that call `update_mmu_cache_range()`.
- Uses SMP helpers for multi-CPU icache invalidation and SLC spinlock serialization.

## Integration Points
- `dma.c` calls `dma_cache_*()` through exported symbols.
- Page-fault completion and page-copy paths rely on `flush_dcache_folio()`, `__flush_dcache_pages()`, and `__inv_icache_pages()`.
- `ioremap` and DMA coherency decisions use `perip_base`, `perip_end`, and `ioc_enable`.

## Risks
- This file encodes hardware-version-specific cache programming models; a wrong path means stale instructions, silent DMA incoherency, or hangs in busy-wait loops.
- IOC setup is intentionally strict and panics on bootloader-preenabled state or illegal aperture geometry.
- Aliasing behavior and PAE40 upper-address programming are subtle and cross-cut many helpers.

## Test/Build Signals
- Runtime signals include correct module/kprobe instruction visibility, coherent DMA on coherent and non-coherent devices, and absence of stale-code faults.
- Boot logs from `arc_cache_mumbojumbo()` and device DMA mode messages validate decoded geometry and IOC policy.
- Build/config signals come from `CONFIG_ARC_HAS_{I,D}CACHE`, `CONFIG_ISA_ARCV2`, PAE/highmem combinations, and successful linkage of exported cache APIs.
