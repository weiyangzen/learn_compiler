# Research: sources/linux/arch/openrisc/mm/cache.c

## Purpose
OpenRISC cache maintenance routines for page and range flushing/invalidation and for cache alias management during mapping updates.

## Important APIs/Data Structures
- functions: `cpu_cache_is_present`, `cache_loop`, `cache_loop_page`, `local_dcache_page_flush`, `local_icache_page_inv`, `local_dcache_range_flush`, `local_dcache_range_inv`, `local_icache_range_inv`
- declarations: `EXPORT_SYMBOL`
- data structures/types: `struct page`, `struct vm_area_struct`, `struct folio`

## Control Flow
The runtime behavior is centered on the functions and labels defined here; the file wires architecture-specific state into generic kernel subsystems using the declarations visible in this translation unit.

## Dependencies
- Direct includes: `asm/spr.h`, `asm/spr_defs.h`, `asm/cache.h`, `asm/cacheflush.h`, `asm/cpuinfo.h`, `asm/tlbflush.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `cpu_cache_is_present`, `cache_loop`, `cache_loop_page`, `local_dcache_page_flush`, `local_icache_page_inv`.
- Integrates directly with generic MM code paths such as page faults, TLB management, cache maintenance, or early memory bring-up.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
