# Research: sources/llvm-project/clang/test/Sema/attr-warning.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-warning.c`
Purpose: tests GNU `warning("msg")` function attribute. Important cases: arity errors, bad placement on parameters/statements, non-string arg, duplicate declarations, incompatibility with `error("...")`, and the rule that the attribute must appear on the first declaration (`foo`). Integration role: preserves front-end declaration-merging policy for warning attributes.
