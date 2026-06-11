# Research: sources/llvm-project/clang/test/Index/remap-load.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/remap-load.c`
Purpose: verify full source loading against a remapped file image. The `RUN` line uses `-test-load-source all -remap-file=...` and `CHECK` expects a remapped function `foo`, parameters `parm1`/`parm2`, and a `parm1 + parm2` expression tree. Integration role is a baseline for remap-aware AST loading; risk is low because the file itself is just a harness.
