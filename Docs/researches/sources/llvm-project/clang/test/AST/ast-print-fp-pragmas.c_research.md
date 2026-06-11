# Research: sources/llvm-project/clang/test/AST/ast-print-fp-pragmas.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-fp-pragmas.c`
Purpose: checks that AST-print preserves floating-point environment pragmas in the right lexical positions. Important symbols are `func_1` through `func_4`, covering `#pragma STDC FENV_ACCESS`, `#pragma STDC FENV_ROUND`, and `#pragma clang fp exceptions(maytrap)` across nested scopes. Integration role: printer regression for pragma-carrying statement metadata that affects codegen semantics.
