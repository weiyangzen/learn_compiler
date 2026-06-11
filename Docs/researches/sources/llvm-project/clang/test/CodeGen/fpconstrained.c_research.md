# Research: sources/llvm-project/clang/test/CodeGen/fpconstrained.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fpconstrained.c`
Purpose: minimal scalar arithmetic check for how front-end FP model settings map to either constrained intrinsics, `contract` FP ops, or fully `fast` operations in C mode. Symbols are globals `f0/f1/f2` and function `foo`; run lines cover strict model, precise contract, fast math with and without contract, and exception modes. Dependencies are command-line flag combinations and LLVM IR selection for `fadd`. Integration role is a concise reference test for the policy matrix; risk is collapsing distinct modes into the same IR.
