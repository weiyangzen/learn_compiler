# Research: sources/linux/arch/riscv/include/asm/pgtable-bits.h

## Purpose
Defines the shared low-level RISC-V PTE bit assignments and software-overloaded flag bits that higher page-table code builds on.

## Important APIs/Data Structures
- Notable constants or macros include `_ASM_RISCV_PGTABLE_BITS_H`, `_PAGE_ACCESSED_OFFSET`, `_PAGE_PRESENT`, `_PAGE_READ`, `_PAGE_WRITE`, `_PAGE_EXEC`.

## Control Flow
There is no standalone runtime body here. The file influences later control flow by defining macros, types, and compile-time switches that other RISC-V code expands.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.
- Compile-time behavior is gated by `CONFIG_MEM_SOFT_DIRTY`, `CONFIG_HAVE_ARCH_USERFAULTFD_WP`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_MEM_SOFT_DIRTY`, `CONFIG_HAVE_ARCH_USERFAULTFD_WP` is enabled and the corresponding RISC-V code paths are compiled or exercised.
