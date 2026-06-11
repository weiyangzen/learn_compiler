# Research: sources/llvm-project/clang/test/CodeGen/2007-06-18-SextAttrAggregate.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-06-18-SextAttrAggregate.c`
Purpose: ABI attribute regression ensuring small integer params keep sign-extension behavior when surrounded by aggregates. Key symbol is `void f(struct s a, char *b, signed char C)` with `i8 signext` check; risk is target-specific calling convention drift.
