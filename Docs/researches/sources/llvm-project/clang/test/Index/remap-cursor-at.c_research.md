# Research: sources/llvm-project/clang/test/Index/remap-cursor-at.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/remap-cursor-at.c`
Purpose: verify cursor lookup with remapped source. There is no local code beyond `RUN`/`CHECK`; the test asks for cursors at two positions in this file while remapping to `Inputs/remap-load-to.c`, expecting `ParmDecl=parm1` and `DeclRefExpr=parm2`. Study note: this isolates cursor-position mapping from parsing logic.
