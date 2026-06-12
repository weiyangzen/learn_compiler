# Research: sources/linux/arch/powerpc/include/asm/book3s/64/hash-4k.h

## Purpose
Defines 64-bit Book3S hash-MMU page-table geometry and helper logic for 4K base pages. It specializes hashed PTE handling, HPTE slot bookkeeping, and transparent hugepage helpers for the 4K layout.

## Important APIs/Data Structures
Important macros include `H_PTE_INDEX_SIZE/H_PMD_INDEX_SIZE/H_PUD_INDEX_SIZE/H_PGD_INDEX_SIZE`, `H_KERN_VIRT_START`, `H_PAGE_*` software bits, fragment sizing macros, and hashed-subpage iteration helpers. Key inline APIs are `__real_pte()`, `__rpte_to_hidx()`, `pte_set_hidx()`, `get_hpte_slot_array()`, `hpte_valid()`, `hpte_hash_index()`, and the `hash__pmd_*huge*` helper declarations.

## Control Flow
Compile-time constants define the 4K hash page-table tree. Runtime helper flow reconstructs real hashed PTE state from a Linux PTE plus slot metadata, iterates hashed subpages when needed, and uses embedded slot arrays in the PMD page to track HPTE group placement.

## Dependencies
Depends on the common hash-mode headers, `real_pte_t` semantics, and transparent hugepage support when enabled. It assumes the 4K hash MMU layout selected by config.

## Integration Points
Pulled in by `book3s/64/hash.h`, then by the main PPC64 pgtable code, so generic MM and hash fault handlers consume these constants indirectly. It also supports 4K remap and hugepage operations specific to hash mode.

## Risks
Hashed subpage accounting and slot metadata are subtle; any mismatch between Linux PTE bits and slot-array bookkeeping can cause wrong HPTE reuse or flush behavior. The 4K-specific hugepage split logic is also easy to regress.

## Test/Build Signals
Build signal is successful compilation of PPC64 hash 4K configurations with and without THP. Runtime signals are correct page faults, remap behavior, and hugepage collapse/withdraw flows on 4K hash systems.
