# Research: sources/llvm-project/clang/test/AST/ast-print-defer-ts.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-defer-ts.c`
Purpose: checks AST-print support for C23 `_Defer` syntax when `-fdefer-ts` is enabled. Important coverage includes single-statement, nested, braced, declaration-containing, and `if`-statement defer bodies in `f()`. Risk is syntax-printer churn as this is a TS/experimental feature.
