# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_mmu.c

## Purpose
`sh_css_mmu.c` coordinates MMU/TLB cache invalidation between the host, MMU devices, and SP firmware.

## Important APIs/Data Structures
The file implements `ia_css_mmu_invalidate_cache()` and `sh_css_mmu_set_page_table_base_index(hrt_data base_index)`. It uses `sh_css_sp_fw.info.sp.invalidate_tlb` metadata, SP DMEM storage, and MMU device IDs.

## Control Flow
`ia_css_mmu_invalidate_cache()` logs entry, checks whether the SP is running, then writes `true` into the SP DMEM symbol for TLB invalidation. `sh_css_mmu_set_page_table_base_index()` iterates all MMU IDs, sets the page-table base index, and invalidates each MMU cache.

## Dependencies
The file includes MMU public/private headers, CSS debug, SP state helpers, firmware metadata, SP accessors, and `mmu_device.h`. It relies on `N_MMU_ID`, `mmu_set_page_table_base_index()`, `mmu_invalidate_cache()`, `sp_address_of()`, and `sp_dmem_store_uint32()`.

## Integration Points
Memory-management code calls these functions after page-table changes or when SP-side DMA proxy state needs a TLB refresh. Firmware loading must have populated `sh_css_sp_fw` before SP DMEM invalidation is meaningful.

## Risks
The local variable loaded from firmware metadata is only cast to void and not otherwise used, suggesting either legacy code or a missing validation path. The SP invalidation write is skipped when SP is not running, so callers must ensure later startup observes correct MMU state.

## Test/Build Signals
Build signals include availability of MMU IDs and SP DMEM symbols. Runtime validation should change page-table base indexes, verify per-MMU invalidation, and exercise SP-running and SP-not-running invalidation calls.
