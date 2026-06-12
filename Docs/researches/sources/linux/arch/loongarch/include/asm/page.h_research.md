# Research: sources/linux/arch/loongarch/include/asm/page.h

## Purpose
Defines the LoongArch-side contract for page, PFN, and address conversion primitives. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: HPAGE_SHIFT, HPAGE_SIZE, HPAGE_MASK, HUGETLB_PAGE_ORDER, ARCH_PFN_OFFSET, copy_user_page, pte_val, __pte, pgd_val, __pgd
- typedefs/aliases: pte, pgtable_t, pgd, pgprot
- functions/hooks: clear_page, copy_page, dmw_virt_to_page, __virt_addr_valid

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as clear_page, copy_page, dmw_virt_to_page, __virt_addr_valid. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/const.h>, <asm/addrspace.h>, <vdso/page.h>, <linux/kernel.h>, <linux/pfn.h>, <asm-generic/memory_model.h>, <asm-generic/getorder.h>
- configuration toggles referenced directly: CONFIG_KFENCE
- externally provided symbols: clear_page, copy_page, shm_align_mask, __kfence_pool, __virt_addr_valid

## Integration Points
Integrated by the memory-management stack. Page-table setup, TLB management, direct-map access, sanitizers, and huge-page code all depend on these definitions being internally consistent.

## Risks
Address-translation mistakes are high impact here. Wrong PFN math, ASID handling, or fixmap boundaries can destabilize boot, corrupt memory, or create hard-to-reproduce TLB bugs.

## Test/Build Signals
Signals come from clean MM builds and from runtime paths that allocate page tables, switch address spaces, map pages, and trigger sanitizer or huge-page code without address faults.
