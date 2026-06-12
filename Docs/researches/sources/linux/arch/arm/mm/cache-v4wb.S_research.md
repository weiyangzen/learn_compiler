# Research: sources/linux/arch/arm/mm/cache-v4wb.S
## Purpose
This file implements write-back ARMv4 cache maintenance, especially for SA110/SA1100-class systems, including line-based coherency and DMA helpers plus a whole-cache flush path driven by reading a dedicated flush alias region.

## Important APIs/Data Structures
- Exported functions: `v4wb_flush_icache_all`, `v4wb_flush_kern_cache_all`, `v4wb_flush_user_cache_range`, `v4wb_flush_kern_dcache_area`, `v4wb_coherent_{kern,user}_range`, `v4wb_dma_{map,unmap}_area`.
- Internal helpers: `v4wb_dma_inv_range`, `v4wb_dma_clean_range`.
- Data symbol: `flush_base`.
- Constants: `CACHE_DLINESIZE`, `CACHE_DSIZE`, `CACHE_DLIMIT`.

## Control Flow
Whole-cache flushing invalidates I-cache, alternates the flush alias base, walks cache lines by reading them to evict/clean, optionally flushes a minicache, and drains the write buffer. Range operations compare size to `CACHE_DLIMIT`, then either fall back to whole-cache flush or iterate line by line with clean/invalidate primitives. DMA map dispatches by direction to clean, invalidate, or flush helpers; unmap is a no-op because ownership transfer semantics already handled the necessary maintenance.

## Dependencies
It depends on CPU-specific cache size selection via Kconfig, assembler support, `proc-macros.S`, and CP15 maintenance instructions. The `FLUSH_BASE` definitions are expected from the broader platform/processor include environment.

## Integration Points
`Makefile` builds it for `CONFIG_CPU_CACHE_V4WB`, selected for StrongARM-style CPUs. It provides the cache and DMA maintenance entry points consumed by the generic ARM cacheflush layer.

## Risks
The backend relies on exact cache geometry and flush-alias behavior; the compile-time `#error Unknown cache size` shows that using it on the wrong CPU is unsupported. Since some helpers clean misaligned edges before invalidation, incorrect line-size assumptions would directly break DMA coherency.

## Test/Build Signals
Build signal is `CONFIG_CPU_CACHE_V4WB`. Runtime signals are correct executable coherency and DMA operation on SA110/SA1100 systems; there are no file-local counters or logs.
