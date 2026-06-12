# Research: sources/linux/arch/riscv/include/asm/pgtable-64.h

## Purpose
Supplies the Sv39/Sv48/Sv57 page-table geometry, NAPOT support, memory-type bits, and folded-level helpers used on 64-bit RISC-V.

## Important APIs/Data Structures
- Callable helpers and entry points include `riscv_page_mtmask`, `riscv_page_nocache`, `riscv_page_io`, `pud_present`, `pud_none`, `pud_bad`.
- Key types or ABI containers include `enum napot_cont_order`, `struct page`, `struct mm_struct`.
- Notable constants or macros include `_ASM_RISCV_PGTABLE_64_H`, `PGDIR_SHIFT_L3`, `PGDIR_SHIFT_L4`, `PGDIR_SHIFT_L5`, `PGDIR_SHIFT`, `PGDIR_SIZE`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `riscv_page_mtmask`, `riscv_page_nocache`, `riscv_page_io`, `pud_present`, `pud_none`, `pud_bad` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_ISA_SVNAPOT`, `CONFIG_TRANSPARENT_HUGEPAGE` select variants.

## Dependencies
- Explicit includes: `linux/bits.h`, `linux/const.h`, `asm/errata_list.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_ISA_SVNAPOT`, `CONFIG_TRANSPARENT_HUGEPAGE`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_ISA_SVNAPOT`, `CONFIG_TRANSPARENT_HUGEPAGE` is enabled and the corresponding RISC-V code paths are compiled or exercised.
