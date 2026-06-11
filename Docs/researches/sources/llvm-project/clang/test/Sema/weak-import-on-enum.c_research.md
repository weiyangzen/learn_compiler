# Research: sources/llvm-project/clang/test/Sema/weak-import-on-enum.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/weak-import-on-enum.c`
Minimal no-diagnostics test ensuring `deprecated` and `weak_import` attributes can coexist on an enum under Apple triples. The only symbol is enum `A`; integration role is guarding attribute attachment/parsing on non-function declarations.
