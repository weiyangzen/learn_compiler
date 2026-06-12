# Research: sources/linux/arch/sparc/mm/srmmu.c

## Purpose
Implements the SPARC32 SRMMU memory-management core: early paging setup, context allocation, no-cache pool management, I/O mappings, and CPU-specific cache/TLB operation selection.

## Important APIs/Data Structures
- Core entry points: `srmmu_paging_init()`, `load_mmu()`, `switch_mm()`, `init_new_context()`, `destroy_context()`, `srmmu_mapiorange()`, `srmmu_unmapiorange()`.
- Key state: `sparc32_cachetlb_ops`, `local_ops`, `srmmu_context_table`, `ctx_free`/`ctx_used`, `srmmu_nocache_pool`, and the per-CPU-type `sparc32_cachetlb_ops` tables.

## Control Flow
- `load_mmu()` probes the MMU type with `get_srmmu_type()`, picks the right cache/TLB implementation, and wraps it with SMP cross-call helpers when needed.
- `srmmu_paging_init()` discovers the context count from PROM, initializes boot memory and the no-cache allocator, inherits PROM mappings, maps the kernel, programs the SRMMU context table, allocates fixed page-table skeletons, and finally initializes software context tracking.
- Runtime paths handle context recycling, `switch_mm()` updates, and optional SMP fan-out for cache/TLB flushes.

## Dependencies
- Depends on PROM helpers from `asm/oplib.h`, boot memory and page-table code, and CPU-family headers such as `swift.h`, `viking.h`, `tsunami.h`, `ross.h`, and `leon.h`.
- Calls assembly helpers exported by `srmmu_access.S`, `swift.S`, `tsunami.S`, and `viking.S`.

## Integration Points
- Sits underneath generic MM setup for SPARC32 and feeds the architecture hook tables consumed by cache flush, TLB flush, DMA sync, and signal-icache update paths.
- Also bridges PROM-discovered hardware information into the kernel MMU configuration.

## Risks
- This file mixes early boot mapping, runtime MMU context bookkeeping, and CPU-family detection; a local mistake can break boot, context rollover, or cache/TLB coherence.
- Runtime patching and per-CPU operation-table selection make interface mismatches between C and assembly especially dangerous.

## Test/Build Signals
- Strong build signal is successful linkage against many arch-private symbols and assembly helpers.
- Runtime signals include `mmu_info()` output, successful boot after PROM mapping inheritance, and correct cache/TLB behavior on the detected SRMMU variant.
