# Research: sources/linux/arch/xtensa/mm/cache.c

**Purpose**
Implements Xtensa cache coherency maintenance for user pages, executable mappings, aliasing D-cache layouts, and MMU cache updates.

**Important APIs/Data Structures**
- Highmem/alias helpers `clear_user_highpage()`, `copy_user_highpage()`, `flush_dcache_folio()`.
- Local flush operations `local_flush_cache_range()` and `local_flush_cache_page()`.
- `update_mmu_cache_range()` and `copy_to_user_page()` integration hooks.
- Uses `PG_arch_1` as an architecture-private coherency/dirty marker.

**Control Flow**
For aliasing caches, the code computes temporary alias mappings, invalidates or flushes coherent copies, and updates `PG_arch_1` to track whether a folio needs cache synchronization. `update_mmu_cache_range()` flushes TLBs first, then performs D/I cache synchronization when executable or aliased mappings become visible. Copy-to-user paths flush/invalidate the relevant alias or kernel mapping depending on whether the physical and virtual colors differ.

**Dependencies**
- Linux folio/page-cache APIs, MMU/TLB helpers, and Xtensa aliasing cache primitives from `mm/misc.S`.
- Relies on highmem temporary mapping ranges such as `TLBTEMP_BASE_1/2`.

**Integration Points**
- Called from generic VM fault/map code and user page-copy helpers.
- Works in tandem with `mm/highmem.c`, `mm/tlb.c`, and assembly cache primitives in `mm/misc.S`.

**Risks**
- Cache aliasing logic is architecture-specific and easy to get subtly wrong, especially around executable mappings and highmem pages.
- `PG_arch_1` carries overloaded meaning (coherent vs dirty depending on context), which raises maintenance risk.
- Overly broad flushes hide correctness issues but can devastate performance.

**Test/Build Signals**
- Build signal: major paths depend on `DCACHE_WAY_SIZE > PAGE_SIZE` and MMU/highmem config shapes.
- Runtime signal: issues show up as stale instructions, data corruption, or hard-to-reproduce aliasing bugs rather than explicit logs.
