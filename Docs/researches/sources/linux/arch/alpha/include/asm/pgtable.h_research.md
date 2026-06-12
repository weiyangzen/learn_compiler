# Research: sources/linux/arch/alpha/include/asm/pgtable.h

## Purpose
Implements Alpha page-table layout, protection encoding, swap PTE format, and low-level helpers used by the MM subsystem.

## Important APIs/Data Structures
- Key callable entry points: `pgprot_modify, pfn_pte, pte_modify, pmd_set, pud_set, pmd_page_vaddr, pte_none, pte_present`.
- Important data structures: `mm_struct, vm_area_struct`.
- Important macros/constants: `_ALPHA_PGTABLE_H, set_pte, PMD_SHIFT, PMD_SIZE, PMD_MASK, PGDIR_SHIFT, PGDIR_SIZE, PGDIR_MASK`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `pgprot_modify, pfn_pte, pte_modify, pmd_set` and the logic expands at compile time.
- Macro definitions such as `_ALPHA_PGTABLE_H, set_pte, PMD_SHIFT, PMD_SIZE` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm-generic/pgtable-nopud.h`.
- Includes `linux/mmzone.h`.
- Includes `asm/page.h`.
- Includes `asm/processor.h`.
- Includes `asm/machvec.h`.
- Includes `asm/setup.h`.
- Includes `linux/page_table_check.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_ALPHA_PGTABLE_H, set_pte, PMD_SHIFT`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
