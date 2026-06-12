# Research: sources/linux/arch/powerpc/include/asm/nohash/32/mmu-44x.h

## Purpose
Defines the nohash 32-bit MMU contract for PPC44x and PPC47x cores: TLB field encodings, supported software page sizes, early boot TLB reservations, and the 44x `mm_context_t` shape used by the rest of the paging code.

## Important APIs/data structures
- `mm_context_t` carries an address-space id, active flag, and `vdso` pointer.
- Global state `tlb_44x_hwater`, `tlb_44x_index`, and patch symbols expose TLB-management watermarks to implementation code.
- Macros such as `PPC44x_TLB_*`, `PPC47x_TLB*`, `PPC44x_TLBE_SIZE`, `mmu_virtual_psize`, and `mmu_linear_psize` define the software view of hardware entries.

## Control flow
This header is declarative: callers compose TLB words with the bitfield macros, choose a page-size constant from the active `CONFIG_PPC_*_PAGES` branch, and use the shift/mask macros to index PGD/PTE data during misses or pinning.

## Dependencies
Depends on `asm/asm-const.h` and on page-table geometry macros such as `PGDIR_SHIFT`, `PTE_SHIFT`, `PGD_T_LOG2`, and `PTE_T_LOG2` coming from the paging headers.

## Integration points
Included via `asm/nohash/mmu.h` when `CONFIG_44x` is set. Its `mm_context_t` and page-size macros are consumed by nohash pgtable, TLB miss, and lowmem pinning code.

## Risks
Bit definitions are hardware-specific; using the wrong TLB size or permission encoding would create silent translation bugs. The fixed linear-page choice of `MMU_PAGE_256M` also constrains lowmem pinning assumptions.

## Test/build signals
Build-time selection fails on unsupported page sizes via `#error`. Useful signals are successful `CONFIG_44x` builds and boot paths that exercise early debug TLB reservation and normal user/kernel mappings.
