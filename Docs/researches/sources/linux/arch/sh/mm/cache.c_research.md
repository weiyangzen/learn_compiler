# Research: sources/linux/arch/sh/mm/cache.c

## Purpose
- Provides the common SH cache-management wrapper layer, exporting generic cache flush/update helpers and dispatching CPU-specific operations through function pointers.

## Important APIs/Data Structures
- Important APIs include the `local_flush_*` function-pointer table, `flush_cache_*` wrappers, `copy_user_highpage()`, `clear_user_highpage()`, and `__update_cache()`.
- Locally defined functions include noop__flush_region, cacheop_on_each_cpu, copy_to_user_page, copy_from_user_page, copy_user_highpage, clear_user_highpage.

## Control Flow
- Generic mm code calls the exported wrappers, which decide whether alias handling is required, clear or test `PG_dcache_clean`, and invoke the per-CPU cache operation callbacks across CPUs when necessary.

## Dependencies
- Includes architecture and kernel interfaces: linux/mm.h, linux/init.h, linux/mutex.h, linux/fs.h, linux/smp.h, linux/highmem.h, linux/module.h, asm/mmu_context.h, ....
- Depends on per-CPU cache init code filling the `local_flush_*` hooks and on mm page/folio state such as `PG_dcache_clean`.

## Integration Points
- Exports symbols for other SH or generic kernel code: EXPORT_SYMBOL(__flush_wback_region);; EXPORT_SYMBOL(__flush_purge_region);; EXPORT_SYMBOL(__flush_invalidate_region);; EXPORT_SYMBOL(copy_user_highpage);.
- This is the central bridge from generic mm/cacheflush APIs to SH CPU-specific implementations.

## Risks
- Alias and cleanliness tracking are easy to get wrong and can cause stale instruction/data views without immediate crashes.

## Test/Build Signals
- File size is 354 lines, which is a rough signal of maintenance complexity and review surface.
- Exports and hook tables are visible build signals; runtime validation needs exec-after-write, page copy/clear, and SMP cache-flush coverage.
