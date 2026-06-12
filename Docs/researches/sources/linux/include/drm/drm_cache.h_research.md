# Research: sources/linux/include/drm/drm_cache.h

## Purpose
This header declares cache flushing, write-combining capability, SWIOTLB need detection, and write-combined memory copy helpers for DRM buffer management. It supports CPU/GPU coherency handling for pages, scatter-gather tables, and virtual ranges.

## Important APIs/data structures
- `drm_clflush_pages()`, `drm_clflush_sg()`, and `drm_clflush_virt_range()` flush CPU caches for DRM memory.
- `drm_need_swiotlb()` reports whether DMA address limitations require SWIOTLB bounce buffering.
- `drm_arch_can_wc_memory()` is an architecture-specific inline capability check for write-combined memory use.
- `drm_memcpy_init_early()` and `drm_memcpy_from_wc()` support optimized copying from write-combined mappings using `iosys_map`.

## Control flow
Drivers call flush helpers before or after CPU access when cache coherency requires it. During initialization or allocation decisions, code checks whether WC memory is safe and whether SWIOTLB is needed. Copy paths can initialize optimized memcpy behavior early and use the WC copy helper for buffer readback.

## Dependencies
The header includes `linux/scatterlist.h`, forward declares `iosys_map`, and uses architecture config macros for PPC, MIPS Loongson64, ARM/ARM64, and LoongArch decisions. Implementations depend on page, SG table, DMA, and iosys-map support.

## Integration points
DRM GEM, TTM, framebuffer, and driver memory paths use this for cache management. Architecture-specific WC policy affects buffer mapping choices throughout display and GPU drivers.

## Risks
Incorrect WC enablement can break coherency, especially where PCIe NoSnoop behavior is unreliable. Missing cache flushes can produce stale scanout or GPU data; unnecessary flushes hurt performance. Architecture conditionals must stay aligned with platform coherency guarantees.

## Test/build signals
Build signals come from DRM memory code across architectures. Runtime signals include GPU buffer coherency tests, framebuffer read/write validation, DMA tests on limited-address devices, and architecture-specific WC mapping behavior.
