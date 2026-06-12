# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_mmu_private.h

## Purpose
This private header declares the low-level CSS MMU page-table base programming hook.

## Important APIs/Data Structures
`sh_css_mmu_set_page_table_base_index(hrt_data base_index)` programs the L1 page-table base index. `hrt_data` comes from `system_local.h`.

## Control Flow
The header documents one-time setup semantics: after ISP power-up the L1 page table can be set, and once set it is protected from further modification.

## Dependencies
It depends on `system_local.h` for the HRT data type and platform MMU register abstraction.

## Integration Points
CSS initialization and memory subsystem setup call this before normal buffer mapping and before `ia_css_mmu_invalidate_cache()` becomes meaningful.

## Risks
Using an address where an index is expected, or vice versa, will break all CSS translations. Reprogramming after protection is active may silently fail or hit hardware faults depending on implementation.

## Test/Build Signals
Build validates HRT type visibility. Runtime signals include successful CSS boot, firmware memory access, and no early MMU faults during first stream start.
