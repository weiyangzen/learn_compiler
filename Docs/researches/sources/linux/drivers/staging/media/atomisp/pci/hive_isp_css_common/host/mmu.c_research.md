# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/mmu.c

## Purpose
This host implementation file provides the C-side operations for the AtomISP CSS ISP core block, using the public/local/private headers to validate IDs and access hardware registers.

## Important APIs/data structures
functions `mmu_set_page_table_base_index`, `mmu_get_page_table_base_index`, `mmu_invalidate_cache`, `mmu_invalidate_cache_all`

## Control flow
The MMU wrappers call `mmu_reg_store()` and `mmu_reg_load()` for page-table-base programming and cache invalidation. `mmu_invalidate_cache_all()` iterates every `mmu_ID_t` and invalidates each cache.

## Dependencies
includes `"mmu_device.h"`.

## Integration points
Called through the `mmu` public interface included by higher-level AtomISP CSS code.

## Risks
Page-table-base index changes and invalidation ordering are low-level operations; missing invalidation after table changes can leave stale translations.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
