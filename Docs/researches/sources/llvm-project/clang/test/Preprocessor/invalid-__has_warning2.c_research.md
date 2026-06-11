# Research: sources/llvm-project/clang/test/Preprocessor/invalid-__has_warning2.c

Source group: `group-006026-0ed4b7b61728`
Grouped report: `Docs/researches/groups/group-006026-0ed4b7b61728_research.md`

## `sources/llvm-project/clang/test/Preprocessor/invalid-__has_warning2.c`
- Purpose: negative parser test for zero-argument `__has_warning()`.
- Important configuration: `%clang_cc1 -verify %s`; checks the specific `too few arguments` diagnostic.
- Integration role / risks / study notes: protects builtin argument validation in preprocessor condition parsing; low surface area, but sensitive to exact diagnostic phrasing.
