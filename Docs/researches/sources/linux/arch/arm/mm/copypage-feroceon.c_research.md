# Research: sources/linux/arch/arm/mm/copypage-feroceon.c

## Purpose
- Implements Marvell Feroceon-optimized page copy/clear helpers that use aggressive prefetching and per-line cache maintenance for user-page population.

## Important APIs/Data Structures
- `feroceon_copy_user_page` assembly-assisted page copy routine.
- `feroceon_copy_user_highpage` and `feroceon_clear_user_highpage` high-level wrappers.
- `struct cpu_user_fns feroceon_user_fns` for CPU backend registration.

## Control Flow
- `feroceon_copy_user_highpage` atomically maps both pages, explicitly calls `flush_cache_page(vma, vaddr, page_to_pfn(from))` on the source alias, then runs the copy loop and unmaps.
- The copy loop reads/stores 32-byte bursts with `pld` prefetches and cleans+invalidates each destination line before the final write-buffer drain.
- `feroceon_clear_user_highpage` writes zero-filled cache lines across the page and drains the write buffer before unmapping.

## Dependencies
- Relies on highmem mapping helpers and `flush_cache_page` from the ARM cache layer.
- Uses ARMv5TE-specific inline assembly expectations (`.arch armv5te`).

## Integration Points
- Plugs into the architecture `cpu_user_fns` dispatch chosen for Feroceon cores.
- Cooperates with alias-management logic by flushing the source user alias before copying.

## Risks
- If the pre-copy `flush_cache_page` call is removed or moved, aliasing caches can expose stale user data in the new page image.
- The hand-unrolled assembly is tightly coupled to page size and cache-line semantics on this CPU family.

## Test/Build Signals
- Builds only when the Feroceon backend is selected.
- Runtime issues surface as intermittent copy-on-write or fault-fill corruption on Marvell ARM systems.
