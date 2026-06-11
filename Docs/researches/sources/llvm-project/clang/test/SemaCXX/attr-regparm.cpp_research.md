# Research: sources/llvm-project/clang/test/SemaCXX/attr-regparm.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-regparm.cpp`
Purpose: ensure `regparm(N)` on member functions is consistent between declarations and out-of-line definitions across x86 targets. This is ABI-affecting redeclaration checking; risk is silent mismatch between declaration and definition calling conventions.
