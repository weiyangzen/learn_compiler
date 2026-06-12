# Research: sources/linux/arch/sh/mm/cache-sh2a.c

## Purpose
- Implements CPU-specific SH cache maintenance for the sh2a variant, wiring architecture cache flush hooks to the hardware’s array/register model.

## Important APIs/Data Structures
- Important interfaces are the variant-specific flush helpers and the `*_cache_init()` routine that assigns the `local_flush_*` callback table.
- Locally defined functions include Copyright, sh2a_invalidate_line, sh2a__flush_wback_region, sh2a__flush_purge_region, sh2a__flush_invalidate_region, sh2a_flush_icache_range.

## Control Flow
- Initialization publishes the variant’s cache callbacks; runtime flush requests then execute variant-specific line, page, range, or full-cache operations, often via uncached execution windows and cache-array walks.

## Dependencies
- Includes architecture and kernel interfaces: linux/init.h, linux/mm.h, asm/cache.h, asm/addrspace.h, asm/processor.h, asm/cacheflush.h, asm/io.h.
- Depends on `asm/cache.h`, `asm/cacheflush.h`, `current_cpu_data`, and the common dispatch layer in `cache.c`.

## Integration Points
- Selected via CPU/config-specific build rules in `arch/sh/mm/Makefile` and used indirectly by generic cacheflush entry points.

## Risks
- These routines intentionally execute from uncached space while touching cache arrays; ordering or return-path mistakes can destabilize the CPU immediately.

## Test/Build Signals
- File size is 188 lines, which is a rough signal of maintenance complexity and review surface.
- The variant object selection in `arch/sh/mm/Makefile` plus the `*_cache_init()` hook assignment are the main build signals; runtime validation needs cache coherency tests on the matching CPU family.
