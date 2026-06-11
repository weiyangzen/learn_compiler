# Research: sources/llvm-project/clang/test/Sema/inline-redef.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/inline-redef.c`
Purpose: checks GNU/C99 inline redefinition rules, including legal redefinition of `extern inline` functions and illegal second normal definitions. Important symbols/config: `GNU_INLINE` macro, functions `f`, `g`, `h`, and mixed-type redefinition cases; integration role is inline/linkage semantic coverage across dialects; risk/study note: behavior differs from ordinary function redefinition, which is the whole point here.
