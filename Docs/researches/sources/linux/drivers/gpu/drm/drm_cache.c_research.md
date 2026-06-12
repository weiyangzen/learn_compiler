# Research: sources/linux/drivers/gpu/drm/drm_cache.c

## Purpose

This file provides DRM cache-management and memory-copy helpers for graphics buffers. It flushes CPU cache lines for pages, scatter-gather tables, and virtual ranges, decides when DMA bounce buffering is needed, and implements a fast write-combining read copy path where supported.

## Important APIs/Data Structures

- Cache flush exports are `drm_clflush_pages()`, `drm_clflush_sg()`, and `drm_clflush_virt_range()`.
- DMA policy helper `drm_need_swiotlb(int dma_bits)` checks Xen PV, memory encryption, and system memory size relative to the DMA address width.
- Copy helper `drm_memcpy_from_wc()` copies between `struct iosys_map` objects, including system memory and I/O memory combinations.
- On x86, `has_movntdqa` gates the optimized non-temporal `movntdqa` path initialized by `drm_memcpy_init_early()`.
- `MEMCPY_BOUNCE_SIZE` defines a small stack bounce buffer used when copying I/O memory to I/O memory.

## Control Flow

- On x86 cache flushes prefer `clflushopt` when `X86_FEATURE_CLFLUSH` exists, with memory barriers before and after; otherwise they fall back to `wbinvd_on_all_cpus()`.
- On powerpc, page flushing maps each page with `kmap_atomic()`, calls `flush_dcache_range()`, and unmaps it. Unsupported architectures emit a one-time warning.
- `drm_need_swiotlb()` first handles Xen PV and confidential-computing memory encryption as mandatory coherent-allocation cases, then scans `iomem_resource` to see whether installed memory exceeds the requested DMA mask.
- `memcpy_fallback()` chooses normal `memcpy()`, `iosys_map_memcpy_to()`, `memcpy_fromio()`, or an I/O-to-I/O bounce-buffer loop based on whether source and destination maps are I/O memory.
- On x86, `drm_memcpy_from_wc()` refuses optimized copying from interrupt context, uses the `movntdqa` path if the static key is enabled, and falls back otherwise. The optimized path requires 16-byte alignment and length multiples or it reverts to `memcpy()`.

## Dependencies

- Architecture-specific cache and CPU feature APIs on x86 and powerpc.
- Kernel memory mapping and I/O helpers such as `kmap_atomic()`, `memcpy_fromio()`, `memcpy_toio()`, and scatter-gather page iteration.
- Xen and confidential-computing platform checks.
- DRM cache declarations and `iosys_map` abstractions.

## Integration Points

- GEM, TTM, framebuffer, and dumb-buffer paths can use these helpers when CPU mappings and device-visible memory need explicit cache maintenance.
- `drm_need_swiotlb()` feeds allocation strategy decisions for devices with limited DMA addressing or host environments that require bounce buffering.
- `drm_memcpy_init_early()` is an early initialization hook for enabling the x86 optimized WC copy path before normal runtime use.

## Risks

- Cache flushing is architecture-dependent; unsupported architectures only warn, so callers must understand whether explicit flushing is meaningful on their platform.
- The x86 optimized copy path uses FPU/SIMD state via `kernel_fpu_begin()` and is not suitable in interrupt context; the function warns and falls back if called there.
- The I/O-to-I/O fallback copies the final short segment using a full bounce-buffer read size, which assumes the low-level I/O helpers can tolerate that access pattern for the mapped range.
- Incorrect DMA bit widths passed to `drm_need_swiotlb()` can select an unsuitable allocation path.

## Test/Build Signals

- Build signals differ by architecture: x86 should compile both CLFLUSH and MOVNTDQA paths, while non-x86 builds should compile the fallback `drm_memcpy_from_wc()`.
- Runtime signals include absence of one-time unsupported-architecture warnings on supported systems and correct framebuffer contents after WC copies.
- Platform tests should cover Xen PV, memory-encrypted guests, and devices whose DMA masks are below installed memory.
