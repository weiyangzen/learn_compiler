# Research: sources/llvm-project/clang/test/CodeGen/tbaa-class.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-class.cpp`
Purpose: large C++ TBAA test over nested classes, inheritance, multiple inheritance, virtual bases, and context-sensitive paths. Functions `g`–`g14` compare same-typed and related-typed field stores, and the old/new metadata blocks show how path-aware TBAA distinguishes subobject context. Risk is alias metadata becoming too coarse across complex class layouts.
