# Research: sources/linux/arch/loongarch/mm/kasan_init.c

## Purpose
This file builds and switches LoongArch KASAN shadow mappings. It translates memory segments to their shadow ranges, allocates shadow page tables and pages, and replaces temporary early-shadow mappings with full shadow coverage for linear memory, modules, vmalloc, and KFENCE-adjacent space.

## Important APIs/data structures
- `kasan_mem_to_shadow()` and `kasan_shadow_to_mem()`: address translation helpers.
- `kasan_early_init()`: validates shadow-range alignment assumptions.
- `kasan_init()`: full initialization entry point.
- Page-table population helpers: `kasan_pgd_populate()`, `kasan_p4d_offset()`, `kasan_pud_offset()`, `kasan_pmd_offset()`, `kasan_pte_offset()`.
- `kasan_alloc_zeroed_page()`: allocates shadow page-table pages from memblock.
- `kasan_pg_dir`: temporary top-level page directory used during shadow setup.

## Control flow
- `mem_to_shadow()` classifies addresses by LoongArch segment (`XKPRANGE_CC`, `UC`, `WC`, `XKVRANGE_VC`) and computes the correct shadow base offset; fixmap addresses fall back to the shared early shadow page.
- `kasan_early_init()` enforces PGDIR alignment of the shadow region.
- `kasan_init()` first rejects configurations where `KASAN_SHADOW_END` would overlap user space because page-directory granularity exceeds supported VA bits.
- It clones `swapper_pg_dir` into `kasan_pg_dir`, switches `PGDH` to the temporary root, flushes TLBs, clears the existing shadow PGDs, and populates the full shadow region with early zero pages.
- It then populates real shadow backing for vmalloc/KFENCE early shadow, the linear map over each memblock memory range, and the modules area.
- Finally it rewrites the early shadow PTEs read-only, clears the zero page, restores the normal `swapper_pg_dir`, flushes TLBs again, and enables generic KASAN.

## Dependencies
- Generic KASAN definitions and helpers from `linux/kasan.h`.
- Memblock allocator and `for_each_mem_range()`.
- LoongArch page-table primitives and TLB flush helpers.
- Early shadow tables/pages declared by generic KASAN code.

## Integration points
- Runs during early MM bring-up after base page tables exist but before the kernel starts relying on full KASAN coverage.
- Coordinates with generic KASAN via `kasan_populate_early_shadow()` and `kasan_init_generic()`.
- Depends on kernel address layout constants such as `VMALLOC_START`, `MODULES_VADDR`, and `KFENCE_AREA_END`.

## Risks
- Segment-to-shadow translation is highly architecture-specific; mistakes silently break poisoning coverage.
- The temporary switch of `PGDH` and shadow PGD clearing is sensitive to current page-table folding mode.
- The code explicitly disables KASAN if PGDIR granularity is too large for `cpu_vabits`; that configuration limit is easy to miss.

## Test/build signals
- Build signals: many compile-time branches for folded page-table levels.
- Runtime signals: warning if KASAN is disabled due to VA-bit mismatch, successful shadow population without boot faults, and normal KASAN poisoning/reporting afterward.
