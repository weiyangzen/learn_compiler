# Research: sources/llvm-project/clang/test/CodeGen/asm_64.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asm_64.c`
Purpose: simple x86_64 smoke test that raw asm strings using extended registers/subregister names `r8`-`r15` survive into IR. Important symbol is `t1`. Integration role is minimal inline-asm passthrough for 64-bit register names; risk is parser rejection or canonicalization bugs for newer register spellings.
