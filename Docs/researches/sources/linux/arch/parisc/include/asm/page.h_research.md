# Research: sources/linux/arch/parisc/include/asm/page.h

## Purpose
Architecture header that defines PARISC page size, address translation, and physical/virtual memory layout macros.

## Important APIs/Data Structures
Named structures: `struct page`, `struct vm_area_struct`. Typedefs/aliases: `pte`, `pgd`, `pgprot`, `pmd`, `pte_t`, `pmd_t`. Primary exported declarations: `clear_page_asm`, `copy_page_asm`. Important macros/constants: `HAVE_ARCH_HUGETLB_UNMAPPED_AREA`, `clear_page`, `copy_page`, `STRICT_MM_TYPECHECKS`, `pmd_val`, `pte_val`, `pgd_val`, `pgprot_val`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `__ASSEMBLER__`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_64BIT`, `BOOTLOADER`, `CONFIG_HUGETLB_PAGE`, `CONFIG_PARISC_PAGE_SIZE_4KB`.

## Dependencies
Direct include dependencies: `linux/const.h`, `vdso/page.h`, `asm/types.h`, `asm/cache.h`, `asm-generic/memory_model.h`, `asm-generic/getorder.h`, `asm/pdc.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_64BIT`, `BOOTLOADER`, `CONFIG_HUGETLB_PAGE`, `CONFIG_PARISC_PAGE_SIZE_4KB`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `__ASSEMBLER__`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_64BIT`, `BOOTLOADER`, `CONFIG_HUGETLB_PAGE`, `CONFIG_PARISC_PAGE_SIZE_4KB` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
