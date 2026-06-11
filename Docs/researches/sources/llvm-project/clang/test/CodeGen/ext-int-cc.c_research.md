# Research: sources/llvm-project/clang/test/CodeGen/ext-int-cc.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/ext-int-cc.c`
Purpose: massive ABI matrix for `_BitInt` parameter and return passing across many targets. Symbols `ParamPassing*` and `ReturnPassing*` functions are just ABI probes; integration role is highly backend-relevant calling convention coverage, with risks in indirect/direct passing thresholds, sign extension, byval/sret, and target-specific peculiarities.
