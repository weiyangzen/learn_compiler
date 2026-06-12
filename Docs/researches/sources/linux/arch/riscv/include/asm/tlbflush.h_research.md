# Research: sources/linux/arch/riscv/include/asm/tlbflush.h

## Purpose
Provides RISC-V memory-management definitions for `tlbflush.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `local_flush_tlb_all`, `local_flush_tlb_all_asid`, `local_flush_tlb_page`, `local_flush_tlb_page_asid`, `flush_tlb_all`, `flush_tlb_mm`.
- Key types or ABI containers include `struct mm_struct`, `struct vm_area_struct`, `struct arch_tlbflush_unmap_batch`.
- Notable constants or macros include `_ASM_RISCV_TLBFLUSH_H`, `FLUSH_TLB_MAX_SIZE`, `FLUSH_TLB_NO_ASID`, `__HAVE_ARCH_FLUSH_PMD_TLB_RANGE`, `local_flush_tlb_all`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `local_flush_tlb_all`, `local_flush_tlb_all_asid`, `local_flush_tlb_page`, `local_flush_tlb_page_asid`, `flush_tlb_all`, `flush_tlb_mm` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_MMU`, `CONFIG_TRANSPARENT_HUGEPAGE` select variants.

## Dependencies
- Explicit includes: `linux/mm_types.h`, `asm/smp.h`, `asm/errata_list.h`.
- Compile-time behavior is gated by `CONFIG_MMU`, `CONFIG_TRANSPARENT_HUGEPAGE`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_MMU`, `CONFIG_TRANSPARENT_HUGEPAGE` is enabled and the corresponding RISC-V code paths are compiled or exercised.
