# Research: sources/llvm-project/clang/test/CodeGen/dllimport.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/dllimport.c`
Purpose: comprehensive dllimport lowering test, including redeclarations, use-before-definition, inline behavior, GNU/MSVC differences, and optimization-level differences. Macros `USEVAR`/`USE` generate consumers; risk areas are whether import is preserved, dropped, or flipped on later definitions, especially across target variants.
