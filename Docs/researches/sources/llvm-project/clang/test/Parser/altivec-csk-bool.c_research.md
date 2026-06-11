# Research: sources/llvm-project/clang/test/Parser/altivec-csk-bool.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/altivec-csk-bool.c`
Purpose: checks that in AltiVec mode, `bool`, `true`, and `false` remain usable as identifiers or macro names in C because they are context-sensitive here. It typedefs an enum named `bool` and defines macros `true` / `false`. Integration role is lexing/parser keyword classification under AltiVec extensions.
