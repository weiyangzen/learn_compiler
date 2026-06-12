# Research: sources/linux/arch/arm/include/asm/cacheflush.h

## Purpose
Defines the ARM32 cache maintenance interface, DMA cache-coherency hooks, VIVT/VIPT-specific flush behavior, and mixed cached/non-cached synchronization helpers.

## Important APIs/data structures
- `struct cpu_cache_fns` and optional `cpu_cache` dispatch table under `MULTI_CACHE`.
- Core cache maintenance hooks `__cpuc_flush_*`, `__cpuc_coherent_*`, `dmac_flush_range`.
- User/kernel helpers `flush_cache_mm/range/pages`, `flush_icache_user_range`, `flush_icache_range`, `flush_dcache_page`, `flush_kernel_vmap_range`, `invalidate_kernel_vmap_range`, `flush_anon_page`, `flush_cache_vmap`, `flush_cache_vunmap`.
- Synchronization helpers `__sync_cache_range_w()`, `__sync_cache_range_r()`, `sync_cache_w()`, `sync_cache_r()`.
- Coherency-exit macro `v7_exit_coherency_flush(level)`.

## Control flow
The header chooses between dispatch-table and direct-symbol cache ops, selects cache-flush strategies based on cache type and architecture version, and provides inline wrappers that conditionally flush only when the current CPU could hold aliases. `__sync_cache_range_w/r()` are particularly important: they clean or flush inner and outer caches so state shared between cached and uncached code paths stays visible. `v7_exit_coherency_flush()` emits a tightly constrained assembly sequence that clears `SCTLR.C`, flushes cache levels, disables local coherency, and forbids intervening memory accesses.

## Dependencies
Depends on `asm/cachetype.h`, `asm/outercache.h`, `asm/glue-cache.h`, `asm/shmparam.h`, `asm/barrier.h`, page/mm types, and outer-cache support when present.

## Integration points
This header is a central architecture contract for memory-management code, DMA mapping, self-modifying code, MCPM state synchronization, vmap/vmalloc, and any subsystem that needs explicit I/D cache coherency on ARM32.

## Risks
Cache maintenance bugs are catastrophic and notoriously hardware-specific. This file contains many configuration-dependent paths and comments that document tricky assumptions, especially around aliasing caches and coherency disable sequences. The mixed cached/non-cached sync helpers are easy to misuse if state variables are not cacheline-isolated.

## Test/build signals
Build signal is successful resolution of either direct cache functions or `cpu_cache` dispatchers. Runtime validation spans MM, DMA, SMP, MCPM, and code-patching scenarios.
