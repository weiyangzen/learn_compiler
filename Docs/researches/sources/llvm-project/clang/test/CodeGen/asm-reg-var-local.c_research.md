# Research: sources/llvm-project/clang/test/CodeGen/asm-reg-var-local.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asm-reg-var-local.c`
Purpose: exercises local register variables bound to a physical register (`rsi`) across asm defs/uses and early-clobber outputs. Important symbols are `foo`, `earlyclobber`, and local `register int a asm("rsi")`. Integration role is register-variable semantics in inline asm lowering; risks are dropping the fixed-register binding or mishandling early-clobber constraints.
