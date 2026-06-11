# Research: sources/llvm-project/clang/test/CodeGen/msp430-align.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/msp430-align.c`
Purpose: verifies target-preferred global alignment on MSP430. `char` stays `align 1`; integers, floats, doubles, long doubles, and pointers are `align 2`. Integration role is target data layout usage in IRGen; risk is over-alignment and data-size regression.
