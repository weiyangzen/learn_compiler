# Research: sources/llvm-project/clang/test/CodeGen/msp430-reloc.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/msp430-reloc.c`
Purpose: crash regression for `-fPIC` MSP430 codegen. `foo` uses `alloca`, local temps, and a `switch`; the only requirement is successful assembly emission. Integration role is backend robustness under PIC relocation; risk is a target crash rather than semantic mismatch.
