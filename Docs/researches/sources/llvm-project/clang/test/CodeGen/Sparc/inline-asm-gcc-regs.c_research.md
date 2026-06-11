# Research: sources/llvm-project/clang/test/CodeGen/Sparc/inline-asm-gcc-regs.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/Sparc/inline-asm-gcc-regs.c`
Purpose: Minimal SPARC inline-asm clobber lowering test. Important symbols are `icc()` and `fcc()`, and the checks verify that GCC-style `"icc"` and `"fcc0"..."fcc3"` clobbers map to LLVM asm clobber lists. Integration role is parser-to-IR plumbing for target-specific register names. Risk/study note: only clobber strings are tested; operand constraints and codegen side effects are not.
