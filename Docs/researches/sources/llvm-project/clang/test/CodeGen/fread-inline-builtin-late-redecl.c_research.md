# Research: sources/llvm-project/clang/test/CodeGen/fread-inline-builtin-late-redecl.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fread-inline-builtin-late-redecl.c`
Purpose: regression for inline builtin shadowing: a compiler-generated `*.inline` helper must disappear once an external definition is later provided. Symbols are `strlen` declarations/definitions, `chesterfield`, `_strlen`, and `blutch`; `CHECK-NOT: strlen.inline` is the core assertion. Dependencies are GNU inline semantics, builtin handling, and late redeclaration cleanup in IR emission. Risk is duplicate or wrong-linkage helper emission when the definitive external symbol arrives late.
