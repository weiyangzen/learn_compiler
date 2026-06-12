# Research: sources/linux/arch/powerpc/include/asm/book3s/64/hash.h

## Purpose
Provides the common 64-bit Book3S hash-MMU page-table interface above the 4K/64K layout specializations. It defines address-space regions, hashed PTE update helpers, and hash-mode-specific page-table semantics.

## Important APIs/Data Structures
Important content includes region IDs and virtual-layout constants, `get_region_id()`, `hash__pmd_same/bad()`, `hash__pud_same/bad()`, `hash__p4d_bad()`, `hash__pte_update_one()`, `hash__pte_update()`, `hash__ptep_set_access_flags()`, `hash__pte_same()`, `hash__pte_none()`, and declarations like `hpte_need_flush()` and `htab_convert_pte_flags()`.

## Control Flow
Compile-time selection imports either the 4K or 64K hash layout. Runtime update flow performs atomic `ldarx/stdcx.` updates against Linux PTEs, optionally propagates the update across hugepage subentries, checks page-table locking, and then schedules HPTE flush work if the old PTE carried `H_PAGE_HASHPTE`.

## Dependencies
Depends on `slice.h`, the chosen `hash-4k.h` or `hash-64k.h`, page-table types, and out-of-line hash-table maintenance code. Some exported helpers are present only under configs like `CONFIG_STRICT_KERNEL_RWX`.

## Integration Points
Sits directly under the main PPC64 pgtable layer and above low-level HPTE management. Generic MM sees its semantics through `book3s/64/pgtable.h`, while hash fault/flush code consumes its helpers directly.

## Risks
This is a correctness-critical synchronization layer: wrong PTE atomic updates or missed `hpte_need_flush()` calls will desynchronize Linux page tables from hardware hash entries. Hugepage propagation and region-ID calculations are additional risk points.

## Test/Build Signals
Build signal is successful PPC64 hash-mode compilation in both 4K and 64K layouts. Runtime confidence comes from correct faulting, mprotect/update behavior, and absence of stale HPTEs after page-table changes.
