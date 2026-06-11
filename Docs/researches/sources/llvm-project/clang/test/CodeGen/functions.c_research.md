# Research: sources/llvm-project/clang/test/CodeGen/functions.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/functions.c`
Purpose: mixed bag of function-call and function-type regressions: old-style declarations, struct return, too-many-args warning, qualifier-insensitive params, incomplete types, function-address decay, and passing function pointers to functions taking function pointers. Important symbols include `foo`, `g`, `f1..f8_test`, `test9`, `b`, `main`, plus struct `foo` and incomplete `struct Incomplete`. Dependencies are C front-end compatibility behavior, call lowering, and warning emission. Integration role is stability across legacy and ill-formed-but-tolerated C patterns; risks are crashes in type canonicalization or incorrect pointer/function lowering.
