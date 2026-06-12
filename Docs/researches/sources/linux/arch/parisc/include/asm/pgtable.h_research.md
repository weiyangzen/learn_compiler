# Research: sources/linux/arch/parisc/include/asm/pgtable.h

## Purpose
Architecture header that defines PARISC core page-table format and TLB-management primitives.

## Important APIs/Data Structures
Named structures: `struct mm_struct`. Defined inline/local routines: `purge_tlb_entries`, `pmd_clear`, `pud_clear`, `pte_dirty`, `pte_young`, `pte_write`, `pte_special`, `pte_mkclean`, `pte_mkold`, `pte_wrprotect`. Important macros/constants: `pa_serialize_tlb_flushes`, `purge_tlb_start`, `purge_tlb_end`, `set_pte`, `pte_ERROR`, `pmd_ERROR`, `pgd_ERROR`, `KERNEL_INITIAL_ORDER`, `KERNEL_INITIAL_SIZE`, `PMD_TABLE_ORDER`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_PGTABLE_LEVELS`, `__ASSEMBLER__`, `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_KALLSYMS`, `CONFIG_HUGETLB_PAGE`, `CONFIG_PARISC_PAGE_SIZE_4KB`, `CONFIG_PARISC_PAGE_SIZE_16KB`.

## Dependencies
Direct include dependencies: `asm/page.h`, `asm-generic/pgtable-nopud.h`, `asm-generic/pgtable-nopmd.h`, `asm/fixmap.h`, `linux/bitops.h`, `linux/spinlock.h`, `linux/mm_types.h`, `asm/processor.h`, `asm/cache.h`. Behavior/layout depends on config guards such as `CONFIG_PGTABLE_LEVELS`, `__ASSEMBLER__`, `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_KALLSYMS`, `CONFIG_HUGETLB_PAGE`, `CONFIG_PARISC_PAGE_SIZE_4KB`, `CONFIG_PARISC_PAGE_SIZE_16KB`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_PGTABLE_LEVELS`, `__ASSEMBLER__`, `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_KALLSYMS`, `CONFIG_HUGETLB_PAGE` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
