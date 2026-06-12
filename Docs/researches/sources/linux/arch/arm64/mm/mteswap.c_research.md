# Research: sources/linux/arch/arm64/mm/mteswap.c

## Purpose
This file preserves ARM64 Memory Tagging Extension metadata across swap-out and swap-in. It stores per-page tag buffers in an xarray keyed by swap entry value and restores them when swapped pages come back into memory.

## Important APIs/Data Structures
- `mte_pages` is a global `xarray` mapping `swp_entry_t.val` to heap-allocated tag storage.
- `mte_allocate_tag_storage()` and `mte_free_tag_storage()` manage the backing buffers.
- `mte_save_tags()`, `mte_restore_tags()`, `mte_invalidate_tags()`, `mte_invalidate_tags_area()` manage tag lifecycle per page or swap type.
- `arch_prepare_to_swap()` and `arch_swap_restore()` are the architecture hooks used by generic swap code.

## Control Flow
- On swap-out, `arch_prepare_to_swap()` checks MTE support, iterates each page in the folio, and saves tags into newly allocated storage keyed by the page's swap entry.
- If any page save fails, already-stored entries for earlier pages in the folio are invalidated.
- On swap-in, `arch_swap_restore()` walks the folio pages and restores tag data from the xarray, incrementing the swap entry value across pages.
- Invalidation can happen for one entry or an entire swap area, erasing xarray entries and freeing the associated storage.

## Dependencies
- Generic page, folio, swap, swapops, slab, and xarray infrastructure.
- ARM64 MTE helpers from `<asm/mte.h>` such as `page_mte_tagged()`, `mte_save_page_tags()`, `try_page_mte_tagging()`, and `mte_restore_page_tags()`.

## Integration Points
- Hooks directly into generic swap through `arch_prepare_to_swap()` and `arch_swap_restore()`.
- Uses `page_swap_entry(page)` as the persistent key linking physical pages to swap slots.
- Bulk invalidation by swap type ties it into swap-device teardown or slot recycling.

## Risks
- Tag storage is global and keyed only by swap entry value, so correctness depends on timely invalidation when slots are reused.
- Save/restore behavior is conditional on MTE support and page tagging state; partial coverage bugs could silently drop tags.
- Allocation failure during swap-out aborts the operation for the folio after cleanup, which is correct but performance-sensitive.

## Test/Build Signals
- Runtime warnings include xarray store failures in `mte_save_tags()`.
- The file is only meaningful on MTE-capable builds and systems; `system_supports_mte()` is the main runtime gate.
- Integration correctness is mostly observable through swap with MTE-tagged pages rather than dedicated init hooks.
