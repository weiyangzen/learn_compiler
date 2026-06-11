# Research: sources/llvm-project/clang/test/CodeGen/asm-call-func.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asm-call-func.c`
Purpose: checks inline asm accepting a function symbol as an immediate-like `n` operand. Important symbols are `callee` and `caller`, with expected asm `rcall $0`. Integration role is operand constraint lowering for function addresses; risk is mis-typing function references or failing to preserve required clobbers.
