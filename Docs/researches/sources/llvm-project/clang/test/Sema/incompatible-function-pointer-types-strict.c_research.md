# Research: sources/llvm-project/clang/test/Sema/incompatible-function-pointer-types-strict.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/incompatible-function-pointer-types-strict.c`
Purpose: validates the stricter warning group `-Wincompatible-function-pointer-types-strict` and its promotion to error. Important symbols/config: `fn_a_t`, `fn_b_t`, functions `a` and `b`, and `soft`/`hard` verification modes; integration role is warning-group separation from normal pointer compatibility; risk/study note: `noreturn`-to-non-`noreturn` assignment is accepted here, while return-type mismatch is not.
