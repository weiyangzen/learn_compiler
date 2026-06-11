# Research: sources/llvm-project/clang/test/Sema/builtin-fpclassification.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-fpclassification.c`
Purpose: tests `__builtin_fpclassify` and `__builtin_isfinite` typing, plus AST shape under `-ast-dump`. `AST_CHECK` mode FileChecks implicit casts and builtin calls; normal mode checks bad classifier arg type and non-floating classification operand errors. Integration role: combines semantic validation with AST stability for floating-point classification builtins.
