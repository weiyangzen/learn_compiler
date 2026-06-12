# Research: sources/linux/arch/powerpc/include/asm/page.h

## Purpose
Defines core PowerPC page and address-translation primitives: hugepage defaults, kernel/physical base relationships, `__va`/`__pa` translation rules, and kernel-address classification.

## Important APIs/data structures
- Hugepage macros `HPAGE_SHIFT`, `HPAGE_SIZE`, `HPAGE_MASK`, `HUGETLB_PAGE_ORDER`, and `HUGE_MAX_HSTATE` describe architecture defaults.
- Base-address macros `KERNELBASE`, `PAGE_OFFSET`, `PHYSICAL_START`, `MEMORY_START`, `VIRT_PHYS_OFFSET`, and `ARCH_PFN_OFFSET` establish the translation model.
- `__va()`, `__pa()`, `virt_to_pfn()`, `pfn_to_kaddr()`, `virt_to_page()`, and `virt_addr_valid()` are the core conversion helpers.
- Externs such as `memstart_addr`, `kernstart_addr`, `virt_phys_offset`, `hpage_shift`, and `kernstart_virt_addr` capture runtime relocation state.

## Control flow
Compile-time and config-dependent branches choose different physical/virtual translation formulas for PPC32 Book-E, PPC64, relocatable kernels, and static kernels. Runtime helpers then translate addresses and validate kernel virtual mappings through those formulas.

## Dependencies
Includes `vdso/page.h`, either `asm/page_64.h` or `asm/page_32.h`, pgtable type headers, and generic memory-model support.

## Integration points
Used throughout the architecture MM, vmalloc, device-tree parsing, page-table code, and any low-level code that converts between physical and virtual addresses.

## Risks
This file encodes subtle relocation and lowmem assumptions, especially for relocatable PPC32 Book-E kernels. A bad `__va`/`__pa` formula breaks nearly every subsystem.

## Test/build signals
Signals include builds across PPC32/PPC64/reloctable combinations and runtime exercise of early boot memory translation, hugepage defaults, and kernel-address validity checks.
