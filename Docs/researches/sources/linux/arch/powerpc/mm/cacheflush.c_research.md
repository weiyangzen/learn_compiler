# Research: sources/linux/arch/powerpc/mm/cacheflush.c

## Purpose
Implements PowerPC instruction/data cache maintenance routines needed when code or user pages are modified. It covers icache range flushes, folio-level dcache/icache sync, and page clear/copy helpers with architecture-specific cache semantics.

## Important APIs and Data Structures
- External entry points include `flush_icache_range()`, `flush_dcache_icache_folio()`, `clear_user_page()`, `copy_user_page()`, and `flush_icache_user_page()`.
- Internal helpers `flush_coherent_icache()`, `invalidate_icache_range()`, `flush_dcache_icache_phys()`, and `__flush_dcache_icache()` encapsulate CPU-family-specific maintenance.
- The code works over `struct folio`, `struct page`, and feature queries such as `CPU_FTR_COHERENT_ICACHE` and `MMU_FTR_TYPE_44x`.

## Control Flow
`flush_icache_range()` first tries the coherent-icache fast path, otherwise cleans dcache and invalidates icache either with 44x-specific `iccci` handling or generic `icbi` over the range. Folio flushing similarly chooses between direct virtual flushing, temporary kmap paths for highmem, or physical-address flushing on older 32-bit cases.

Page clear/copy helpers zero or copy memory and then mark the page dcache-dirty for later icache safety. User-page icache flushing maps the page locally, flushes the requested subrange, and unmaps it.

## Dependencies
Depends on PowerPC cache/TLB primitives, highmem mapping helpers, folio APIs, and kprobe annotations. The physical-page helper uses inline assembly with MMU-disabled accesses on some configurations.

## Integration Points
Generic code execution, module/text patching, user page setup, and executable page faults all rely on these routines to make modified instructions visible. The file also exposes exported symbols used by broader kernel subsystems and architecture code.

## Risks
Cache coherency behavior differs sharply across CPU families; using the wrong path can leave stale instructions executing or discard dirty data. The highmem/physical-address fallback paths are especially sensitive because they switch addressing mode assumptions and use low-level barriers directly.

## Test and Build Signals
`flush_icache_range()` and `flush_dcache_icache_folio()` are exported, and `flush_dcache_icache_phys` is explicitly marked `NOKPROBE_SYMBOL`. Major compile-time branches depend on `CONFIG_HIGHMEM`, `CONFIG_44x`, and MMU feature flags.
