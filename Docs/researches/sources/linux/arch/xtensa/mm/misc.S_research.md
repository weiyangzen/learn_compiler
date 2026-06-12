# Research: sources/linux/arch/xtensa/mm/misc.S

**Purpose**
Contains low-level page clear/copy and cache-maintenance assembly primitives, including alias-aware temporary mappings used by the Xtensa MM subsystem.

**Important APIs/Data Structures**
- Page primitives: `clear_page`, `copy_page`, `clear_page_alias`, `copy_page_alias`.
- Cache helpers such as `__invalidate_icache_range`, `__flush_dcache_range`, `__invalidate_dcache_range`, `__invalidate_icache_all`, `__flush_invalidate_dcache_all`, and page-specific alias variants.
- Temporary mapping anchors `__tlbtemp_mapping_start`, `__tlbtemp_mapping_itlb`, and `__tlbtemp_mapping_end`.

**Control Flow**
The file provides the assembly workhorses that C MM code calls when it needs page clearing/copying or explicit D/I cache invalidation. Several routines establish temporary alias mappings to operate on pages by physical color, then perform line/page/range flush or invalidate operations before returning.

**Dependencies**
- Xtensa assembly macros, cache/TLB ISA primitives, and MMU layout constants such as temporary mapping bases.

**Integration Points**
- Directly consumed by `mm/cache.c`, `mm/highmem.c`, and other Xtensa memory-management code.
- Exported range helpers are also callable by wider architecture code.

**Risks**
- These are privileged assembly primitives; correctness depends on exact cache line, alias, and temporary mapping semantics.
- Any mismatch with C-side assumptions about temporary address ranges can cause multihit faults or stale cache lines.

**Test/Build Signals**
- Build signal: assembled into the core Xtensa MM objects and exports several cache helper symbols.
- Runtime signal: failures manifest as cache incoherency, page-copy corruption, or low-level MM faults.
