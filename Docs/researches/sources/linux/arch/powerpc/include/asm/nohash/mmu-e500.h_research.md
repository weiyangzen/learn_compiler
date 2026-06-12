# Research: sources/linux/arch/powerpc/include/asm/nohash/mmu-e500.h

## Purpose
Defines the Book3E/e500 MMU contract: MAS register fields, TLB capability encodings, page-size catalogs, per-core TLB data, and translation-size helpers for nohash Book-E systems.

## Important APIs/data structures
- Extensive `MAS0`..`MAS8`, `MMUCFG_*`, `TLBnCFG_*`, `TLBnPS_*`, and `TLBILX_*` macros describe hardware programming fields.
- `mm_context_t` and `struct mmu_psize_def` establish per-mm context and supported page sizes.
- `shift_to_mmu_psize()` and `mmu_psize_to_shift()` map Linux shifts to MMU page-size ids.
- `struct tlb_core_data`, `tlbcam_index`, `mmu_psize_defs[]`, `mmu_linear_psize`, `mmu_vmemmap_psize`, `linear_map_top`, and `book3e_htw_mode` expose runtime MMU state.

## Control flow
The header is primarily declarative. TLB miss, map, and invalidation code use the MAS/TLB macros to build entries, while paging code uses the page-size tables and helpers to select translation sizes and linear-map parameters.

## Dependencies
Depends on `asm/bug.h`, `asm/percpu.h`, and broader architecture definitions such as `MMU_PAGE_COUNT` and Book3E exception/TLB data structures.

## Integration points
Included via `asm/nohash/mmu.h` for `CONFIG_PPC_E500`. It is foundational to nohash Book3E pgtable code, TLB management, and huge/linear mapping logic.

## Risks
This file defines the hardware/software ABI for the e500 MMU. Incorrect bit encodings or page-size tables would propagate into every TLB operation and are difficult to debug after boot.

## Test/build signals
Signals include Book3E/e500 builds, boot-time TLB setup, linear-map initialization, and code paths that convert between Linux page shifts and MMU page-size ids.
