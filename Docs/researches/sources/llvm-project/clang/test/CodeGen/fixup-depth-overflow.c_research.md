# Research: sources/llvm-project/clang/test/CodeGen/fixup-depth-overflow.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fixup-depth-overflow.c`
Purpose: regression for EH-scope fixup depth overflow with many gotos to a not-yet-emitted label. Macro-generated `M1000` expansion in `f` stresses CFG bookkeeping; risk is bogus cleanup threading or integer overflow in internal fixup stacks.
