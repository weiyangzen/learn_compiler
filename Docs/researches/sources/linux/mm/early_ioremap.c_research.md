# Research: sources/linux/mm/early_ioremap.c

## Purpose

`early_ioremap.c` provides generic early boot temporary mapping support for architectures that need to access I/O or physical memory before normal `ioremap()` and `memremap()` facilities are available. Under MMU builds, it maps physical ranges through fixed-address slots; under non-MMU builds, it returns direct physical-address casts.

## Important APIs/Data Structures

- `prev_map[]`, `prev_size[]`, and `slot_virt[]` track active fixed-map slots, original requested sizes, and slot virtual bases.
- `early_ioremap_setup()` initializes per-slot virtual addresses from `FIX_BTMAP_BEGIN`.
- `__early_ioremap()` is the core mapper. It finds a free slot, validates size/wraparound, aligns the physical range to pages, checks that it fits in `NR_FIX_BTMAPS`, installs fixmap entries, and returns an offset-adjusted virtual address.
- `early_iounmap()` validates the address and size against a tracked slot, clears the corresponding fixmap entries, and marks the slot free.
- `early_ioremap()`, `early_memremap()`, `early_memremap_ro()`, and optional `early_memremap_prot()` provide protection-specific wrappers.
- `copy_from_early_mem()` copies physical memory in chunks small enough to fit the fixed-map window.
- `early_memremap_pgprot_adjust()` is a weak architecture hook for adjusting memory mapping protections.

## Control Flow

During setup, all slot bases are computed. A mapping request chooses the first unused slot, rejects invalid ranges, aligns the physical range, and programs each page with `__early_set_fixmap()` before paging init or `__late_set_fixmap()` after `early_ioremap_reset()`. Unmap reverses the process by matching the original returned address, checking the requested size against `prev_size[]`, recomputing the number of pages, and clearing each fixmap slot.

`copy_from_early_mem()` loops until the requested byte count is copied, mapping at most `MAX_MAP_CHUNK` minus initial page slop per iteration and unmapping after each copy.

## Dependencies

This file depends on architecture fixmap definitions, early fixmap setters, optional late fixmap hooks, page alignment helpers, initcall/early-param infrastructure, and protection constants such as `FIXMAP_PAGE_IO`, `FIXMAP_PAGE_NORMAL`, and optionally `FIXMAP_PAGE_RO`.

## Integration Points

Boot code and early architecture/platform initialization call these helpers when they must inspect firmware tables, device registers, or memory ranges before normal vmalloc/ioremap infrastructure exists. `early_param("early_ioremap_debug", ...)` enables stack-dumping diagnostics, and `late_initcall(check_early_ioremap_leak)` reports leaked early mappings after boot.

## Risks

Slot exhaustion returns `NULL` and can break early boot paths that assume mapping availability. Size mismatches on unmap leave the slot allocated, which is useful for diagnostics but can cascade into later exhaustion. Architectures that permit use after paging initialization must provide working `__late_set_fixmap()` and `__late_clear_fixmap()` hooks; otherwise those paths intentionally `BUG()`. The code warns if used after `SYSTEM_RUNNING`, reflecting that these APIs are only for early init.

## Test/Build Signals

MMU builds exercise fixed-map slot logic; non-MMU builds compile to direct address casts and no-op unmap. Runtime diagnostics include `early_ioremap_debug` stack traces and late leak warnings. Build coverage depends on architecture-provided fixmap constants and optional protection hooks.
