# Research: sources/linux/arch/arm/mm/cache.c

## Purpose
- Defines the per-CPU `struct cpu_cache_fns` tables that bind each supported ARM cache implementation to the low-level instruction/data cache maintenance entry points used by the rest of the architecture code.

## Important APIs/Data Structures
- `struct cpu_cache_fns` instances such as `v4_cache_fns`, `v6_cache_fns`, `v7_cache_fns`, `b15_cache_fns`, and `nop_cache_fns`.
- Function-pointer slots for `flush_icache_all`, `flush_kern_all`, `flush_user_range`, `coherent_user_range`, `flush_kern_dcache_area`, `dma_map_area`, `dma_unmap_area`, and `dma_flush_range`.
- CPU-family specific extern declarations (`v4_*`, `v4wb_*`, `v6_*`, `v7_*`, `b15_flush_kern_cache_all`, `v7m_*`) supplied by assembly or other low-level cache backends.

## Control Flow
- There is no runtime logic beyond static data initialization: build-time configuration gates which cache-function table objects are emitted.
- Each selected CPU/cache family populates the same vtable shape, letting generic ARM cache and DMA code dispatch through a uniform ABI.
- The Broadcom B15 variant overrides only `.flush_kern_all` when `CONFIG_CACHE_B15_RAC` is enabled and otherwise reuses the v7 implementation.

## Dependencies
- Includes `asm/cacheflush.h` for `struct cpu_cache_fns` and the architecture cache ABI.
- Depends on low-level cache maintenance symbols defined elsewhere in the ARM cache backend.

## Integration Points
- Consumed by ARM processor setup code that selects the active `cpu_cache` operations for the running core.
- The DMA mapping path reaches these tables indirectly through `dma.h` when `MULTI_CACHE` routes `dmac_map_area`/`dmac_unmap_area` through `cpu_cache`.

## Risks
- A mismatched vtable slot can corrupt cache/TLB coherency semantics globally because every higher-level flush path assumes the callbacks implement the exact architecture contract.
- Configuration skew between selected cache family and available backend symbols fails the build or, worse, binds the wrong maintenance routine to the current CPU.

## Test/Build Signals
- Compile-time signals come from `CONFIG_CPU_CACHE_*` and `CONFIG_CACHE_B15_RAC`.
- Link failures around `*_flush_*` or `*_dma_*` symbols indicate the chosen cache backend is incomplete.
- Runtime regressions show up as instruction/data coherency bugs, DMA visibility failures, or stale icache after code generation.
