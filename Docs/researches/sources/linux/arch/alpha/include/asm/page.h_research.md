# Research: sources/linux/arch/alpha/include/asm/page.h

## Purpose
This header defines Alpha page-level memory abstractions: page-table scalar types, kernel virtual base, physical/virtual conversion macros, and page operation declarations.

## Important APIs/data structures
- Page operations: `clear_page`, `copy_page`, and `copy_user_page` aliasing.
- Optional strict MM type wrappers: `pte_t`, `pmd_t`, `pgd_t`, `pgprot_t` plus `*_val()` and constructor macros.
- `pgtable_t` typedef.
- `PAGE_OFFSET`: selected by `USE_48_BIT_KSEG`.
- Address conversion macros `__pa(x)`, `__va(x)`, `virt_to_page`, `virt_addr_valid`.
- Convenience macro `vma_alloc_zeroed_movable_folio`.

## Control flow
The only compile-time branching chooses strict type-checking wrappers versus raw unsigned long page-table types, and 48-bit versus 43-bit KSEG page offset constants.

## Dependencies
- `linux/const.h`, `asm/pal.h`, `vdso/page.h`, and generic memory-model/getorder headers.

## Integration points
- Foundational for Alpha MM code, page-table code, folio allocation helpers, and any kernel code converting between kernel virtual addresses and PFNs/pages.
- Used indirectly by boot/I/O code through `PAGE_OFFSET` and page-shift semantics.

## Risks
- `PAGE_OFFSET` and `__pa/__va` must align exactly with the chosen kernel segment model.
- Switching off strict type checks trades safety for compiler simplicity; consumers must handle both forms correctly.

## Test/build signals
- Build signal is universal across Alpha MM and core kernel code.
- Runtime signals include correct page clearing/copying and correct translation between virtual addresses and PFNs.
