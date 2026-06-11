# Research: sources/llvm-project/clang/test/Sema/sign-conversion.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/sign-conversion.c`
Small `-Wsign-conversion` test ensuring direct initialization and conditional-operator conversions that change signedness warn, while left shift of literal `1` remains specially accepted. It targets warning classification rather than core semantics.
