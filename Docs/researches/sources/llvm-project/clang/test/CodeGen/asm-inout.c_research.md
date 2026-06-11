# Research: sources/llvm-project/clang/test/CodeGen/asm-inout.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asm-inout.c`
Purpose: checks read-write operand lowering for memory, register, named alternatives, immediate truncation, MMX/vector registers, and tied constraints. Important symbols are `test1` through `test6` plus `foo`; checks focus on duplicated memory operands, explicit loads/stores around `+r`, and exact vector operand types. Integration role is constraint parsing and operand materialization; risks are wrong operand duplication, missing truncation, or type mismatches for vector register classes.
