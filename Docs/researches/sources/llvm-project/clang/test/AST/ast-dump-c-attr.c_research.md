# Research: sources/llvm-project/clang/test/AST/ast-dump-c-attr.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-c-attr.c`
Purpose: verifies C23/C-style attribute syntax on vars, enums, structs, fields, parameters, and functions in C mode. Symbols `Test1` through `Test11` cover `[[deprecated]]` with and without messages; integration is C frontend attribute attachment and dump formatting rather than C++-specific paths. Risk is modest and mainly around source-range spelling for standard-attribute syntax.
