# Research: sources/linux/arch/csky/include/asm/pgtable.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ASM_CSKY_PGTABLE_H, PGDIR_SHIFT, PGDIR_SIZE, PGDIR_MASK, USER_PTRS_PER_PGD, PTRS_PER_PGD. The header comment states: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Key named items: set_pte, set_pmd, pmd_none, pmd_present, pmd_clear, pte_read, pte_write, pte_dirty. Structures or typed state: file, vm_fault, vm_area_struct. Notable macros/constants: __ASM_CSKY_PGTABLE_H, PGDIR_SHIFT, PGDIR_SIZE, PGDIR_MASK, USER_PTRS_PER_PGD, PTRS_PER_PGD, PTRS_PER_PMD, PTRS_PER_PTE. External interfaces referenced or declared: load_pgd, phys_mem_access_prot, paging_init. Direct header dependencies start with: asm/fixmap.h, asm/memory.h, asm/addrspace.h, abi/pgtable-bits.h, asm-generic/pgtable-nopmd.h.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
The file directly includes asm/fixmap.h, asm/memory.h, asm/addrspace.h, abi/pgtable-bits.h, asm-generic/pgtable-nopmd.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. It also relies on externally provided symbols such as load_pgd, phys_mem_access_prot, paging_init. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
The header sits in the middle of the architecture include graph and is meant to be pulled indirectly by kernel core code as well as directly by arch-specific .c/.S files.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time. The file relies on memory-ordering or atomic-instruction semantics, so correctness depends on exact barrier placement and CPU feature assumptions. User-memory or privilege-boundary handling is visible here, which raises the risk of security-sensitive access-control regressions.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
