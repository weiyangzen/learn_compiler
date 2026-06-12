# Research: sources/linux/arch/riscv/include/asm/pgtable-32.h

## Purpose
Supplies the Sv32 page-table geometry and bit encodings used when building 32-bit RISC-V page tables.

## Important APIs/Data Structures
- Notable constants or macros include `_ASM_RISCV_PGTABLE_32_H`, `PGDIR_SHIFT`, `PGDIR_SIZE`, `PGDIR_MASK`, `MAX_POSSIBLE_PHYSMEM_BITS`, `_PAGE_PFN_MASK`.

## Control Flow
There is no standalone runtime body here. The file influences later control flow by defining macros, types, and compile-time switches that other RISC-V code expands.

## Dependencies
- Explicit includes: `asm-generic/pgtable-nopmd.h`, `linux/bits.h`, `linux/const.h`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This file is mostly compile-time validated through the RISC-V translation units that include it; runtime coverage depends on whichever subsystem consumes those definitions.
