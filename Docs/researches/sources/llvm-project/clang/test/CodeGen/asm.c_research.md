# Research: sources/llvm-project/clang/test/CodeGen/asm.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asm.c`
Purpose: large general inline-asm coverage file spanning module asm ordering, tied outputs, memory operands, named operands/modifiers, bitfields, x87, AVX clobbers, `asm goto`, pointer constraints, exotic constraint modifiers, and atomic-style patterns. Important symbols are `t1` through `t34`; each checks a different exact asm signature in IR. Integration role is broad regression coverage for inline asm lowering; study note is that this file is a dense reference for how Clang maps GNU asm syntax to LLVM constraint strings.
