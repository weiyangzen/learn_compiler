# Research: sources/llvm-project/clang/test/SemaCXX/warn-missing-variable-declarations.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-missing-variable-declarations.cpp`
Purpose: variable-scope analogue of missing prototypes, under `-Wmissing-variable-declarations`. Key coverage includes globals, namespace variables, `static`/`extern`, inline/constexpr vars, variable templates and specializations, with documented FIXME on linkage inheritance; integration is linkage analysis for variables rather than functions.
