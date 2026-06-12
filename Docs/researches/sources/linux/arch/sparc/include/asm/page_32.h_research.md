# Research: sources/linux/arch/sparc/include/asm/page_32.h

## Purpose
Defines SPARC32 page operations, physical-bank description, MMU-related typedefs, kernel virtual/physical translation macros, and unmapped-base policy.

## Important APIs/Data Structures
- Page operations: `clear_page`, `copy_page`, `clear_user_page`, `copy_user_page`.
- Physical memory map struct `sparc_phys_banks` and array `sp_banks`.
- Conditional strict type-check wrappers for `pte_t`, `iopte_t`, `pmd_t`, `pgd_t`, `ctxd_t`, `pgprot_t`, `iopgprot_t`, and `pgtable_t`.
- Address translation macros `__pa`, `__va`, `virt_to_phys`, `phys_to_virt`, `virt_to_page`, `virt_addr_valid`, `ARCH_PFN_OFFSET`, `TASK_UNMAPPED_BASE`.

## Control Flow
Early memory setup populates `sp_banks`, later MM code uses the typedefs and translation macros to manipulate page tables and convert between kernel virtual and physical addresses. User-page operations also flush pages to RAM after copy/clear.

## Dependencies
- Includes `<vdso/page.h>`, generic memory-model helpers, and relies on `sparc_flush_page_to_ram`.

## Integration Points
Every SPARC32 MM path, DMA-adjacent code using `__pa/__va`, and early physical-memory discovery depend on this header.

## Risks
Address-translation macros assume `phys_base` and `pfn_base` are correct. Wrong values break the entire kernel memory model. The optional strict typechecking can also expose latent mismatches.

## Test/Build Signals
Build signal is successful SPARC32 MM compilation. Runtime signals are correct page copying, user mappings, and physical-memory discovery.
