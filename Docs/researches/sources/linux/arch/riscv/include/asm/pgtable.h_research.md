# Research: sources/linux/arch/riscv/include/asm/pgtable.h

## Purpose
Collects the top-level RISC-V virtual-memory layout, page-protection encodings, page-table type wiring, and generic MM integration hooks.

## Important APIs/Data Structures
- Callable helpers and entry points include `pmd_present`, `pmd_none`, `pmd_bad`, `pmd_leaf`, `set_pmd`, `pmd_clear`.
- Key types or ABI containers include `struct pages`, `struct page`, `struct pt_alloc_ops`, `struct mm_struct`, `struct vm_area_struct`, `struct vm_fault`.
- Notable constants or macros include `_ASM_RISCV_PGTABLE_H`, `KERNEL_LINK_ADDR`, `KERN_VIRT_SIZE`, `ADDRESS_SPACE_END`, `PTRS_PER_PGD`, `PTRS_PER_PTE`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `pmd_present`, `pmd_none`, `pmd_bad`, `pmd_leaf`, `set_pmd`, `pmd_clear` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_MMU`, `CONFIG_RELOCATABLE`, `CONFIG_PHYS_RAM_BASE`, `CONFIG_64BIT`, `CONFIG_SPARSEMEM_VMEMMAP` select variants.

## Dependencies
- Explicit includes: `linux/mmzone.h`, `linux/sizes.h`, `asm/pgtable-bits.h`, `asm/page.h`, `asm/tlbflush.h`, `linux/mm_types.h`, `asm/compat.h`, `asm/cpufeature.h`, `asm/pgtable-64.h`, `asm/pgtable-32.h`.
- Compile-time behavior is gated by `CONFIG_MMU`, `CONFIG_RELOCATABLE`, `CONFIG_PHYS_RAM_BASE`, `CONFIG_64BIT`, `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_RISCV_ISA_SVNAPOT`, `CONFIG_HAVE_ARCH_USERFAULTFD_WP`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_MMU`, `CONFIG_RELOCATABLE`, `CONFIG_PHYS_RAM_BASE`, `CONFIG_64BIT`, `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_TRANSPARENT_HUGEPAGE` is enabled and the corresponding RISC-V code paths are compiled or exercised.
