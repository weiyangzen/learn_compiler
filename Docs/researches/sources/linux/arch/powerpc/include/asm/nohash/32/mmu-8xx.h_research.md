# Research: sources/linux/arch/powerpc/include/asm/nohash/32/mmu-8xx.h

## Purpose
Describes the MPC8xx software-tablewalk MMU model: SPR encodings, TLB load semantics, supported page sizes, per-mm context shape, and helper logic used to pick vmap mapping sizes.

## Important APIs/data structures
- Register/bit macros for `SPRN_MI_*`, `SPRN_MD_*`, `MI_*`, and `MD_*` describe how instruction/data TLB entries are synthesized.
- `mm_context_t` adds `pte_frag` alongside ASID state and `vdso`.
- `struct mmu_psize_def` plus `mmu_psize_defs[]`, `shift_to_mmu_psize()`, and `mmu_psize_to_shift()` map Linux page shifts to 8xx MMU page-size ids.
- `arch_vmap_try_size()`, `arch_vmap_pte_range_map_size()`, and `arch_vmap_pte_supported_shift()` drive 4K/16K/512K vmap decisions.

## Control flow
At runtime, miss handlers program SPRs using these masks, `mmu_pin_tlb()` can reserve mappings, and vmap code consults the inline helpers to choose the largest aligned size that both the address range and PFN alignment permit.

## Dependencies
Uses `linux/mmdebug.h` and `linux/sizes.h`; expects MMU page-count constants and the `SPRN_IMMR` accessor environment from the architecture headers.

## Integration points
Selected by `asm/nohash/mmu.h` under `CONFIG_PPC_8xx`. It feeds 8xx pgtable code, TLB miss handlers, kernel mapping pinning, and vmalloc/vmap sizing.

## Risks
The 8xx model overloads protection and accessed semantics into APG/software bits, so mismatched assumptions between miss handlers and PTE layout can break access control. The variable fragment sizing for 16K pages also affects allocation code.

## Test/build signals
Useful signals are `CONFIG_PPC_8xx` builds with both 4K and 16K pages, plus runtime coverage of vmap sizing, TLB miss handling, and `mmu_pin_tlb()` boot paths.
