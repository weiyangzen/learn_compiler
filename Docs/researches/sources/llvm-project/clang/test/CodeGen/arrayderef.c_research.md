# Research: sources/llvm-project/clang/test/CodeGen/arrayderef.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/arrayderef.c`
Purpose: regression test that `&Foo->y[ix]` still emits the needed load instead of being misread as an `offsetof`-style pattern. Important symbols are `struct foo`, global `Foo[1]`, and `bar`. It sits in expression/addressing IRGen; risk is losing the base-pointer load when array-dereference syntax is near historically confusing offsetof-like forms.
