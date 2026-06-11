# Research: sources/llvm-project/clang/test/Analysis/taint-checker-callback-order-has-definition.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-checker-callback-order-has-definition.c`
Purpose: debug-only taint checker test for callback ordering when the callee has a definition. `fopen` and a defined `fgets` trigger `PreCall` “prepare tainting arg index” lines and `PostCall` “actually wants to taint” lines, with `nested_call()` inside `fgets` guarding against adding taint to nonexistent arguments. Integration role: validates event sequencing in GenericTaintChecker with inlined bodies present. Risk is misordered or duplicated taint application during nested call analysis.
