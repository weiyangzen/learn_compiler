# Research: sources/llvm-project/clang/test/CodeGen/2004-03-15-SimpleIndirectGoto.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-03-15-SimpleIndirectGoto.c`
Purpose: regression for GNU labels-as-values and indirect goto lowering. Important symbols are `static const void *l[] = {&&lab0, &&end};` and `goto *l[*pc];`; integration role is non-standard control flow emission.
