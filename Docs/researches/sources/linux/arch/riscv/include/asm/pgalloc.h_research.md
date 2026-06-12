# Research: sources/linux/arch/riscv/include/asm/pgalloc.h

## Purpose
Implements RISC-V page-table allocation and population helpers for PTE/PMD/PUD/P4D/PGD levels and TLB-gather teardown paths.

## Important APIs/Data Structures
- Callable helpers and entry points include `pmd_populate_kernel`, `pmd_populate`, `pud_populate`, `p4d_populate`, `p4d_populate_safe`, `pgd_populate`.
- Key types or ABI containers include `struct mm_struct`, `struct mmu_gather`.
- Notable constants or macros include `_ASM_RISCV_PGALLOC_H`, `__HAVE_ARCH_PUD_FREE`, `pud_free`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `pmd_populate_kernel`, `pmd_populate`, `pud_populate`, `p4d_populate`, `p4d_populate_safe`, `pgd_populate` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_MMU` select variants.

## Dependencies
- Explicit includes: `linux/mm.h`, `asm/sbi.h`, `asm/tlb.h`, `asm-generic/pgalloc.h`.
- Compile-time behavior is gated by `CONFIG_MMU`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_MMU` is enabled and the corresponding RISC-V code paths are compiled or exercised.
