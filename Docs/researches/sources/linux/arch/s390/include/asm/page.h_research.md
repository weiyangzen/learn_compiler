# Research: sources/linux/arch/s390/include/asm/page.h

## Purpose
Defines fundamental s390 page geometry, page-type wrappers, storage-key helpers, physical/virtual address translation rules, and kernel image layout constants.

## Important APIs/data structures
Key pieces include hugepage constants like `HPAGE_SHIFT`, typed wrappers `pgprot_t`/`pte_t`/`pmd_t`/`pud_t`/`p4d_t`/`pgd_t`, storage-key helpers `page_set_storage_key()`, `page_get_storage_key()`, `page_reset_referenced()`, memory-layout state `struct vm_layout`, and translation helpers `__pa()`, `__pa32()`, `__va()`, `pfn_to_virt()`, and `virt_to_pfn()`.

## Control flow
Most logic is inline and direct: copy-page uses `mvcl`, storage-key helpers choose mapped versus unmapped instructions, and physical-address translation branches on whether the address lies before or after the KASLR offset. Decompressor builds bypass the normal debug/layout logic with simplified translations.

## Dependencies
Depends on s390 assembly helper macros, VDSO page definitions, and setup/KASLR configuration. Many later MM headers build on these core types and translation routines.

## Integration points
This header underpins nearly every memory-management path on s390: page tables, hugepages, storage keys, KASLR/identity mapping, KFENCE/KMSAN layout, crash-dump address translation, and generic MM code through typed page-table wrappers.

## Risks
This is foundational MM ABI. Small mistakes in `__pa()`/`__va()`, hugepage constants, or page-type wrappers would cascade into page-table corruption and impossible-to-debug address faults. The split between decompressor and normal kernel paths is another common source of divergence risk.

## Test/build signals
Signals are broad: stable boot, correct KASLR layout, functioning page allocation and translation, and successful use of storage-key instructions. Build-time compatibility with later MM headers is necessary but only system-level execution validates the semantics.
