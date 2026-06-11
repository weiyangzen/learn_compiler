# Research: sources/llvm-project/clang/test/Sema/calling-conv-complete-params.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/calling-conv-complete-params.c`
Purpose: calling-convention completeness checks for parameters passed by value under `__stdcall`, `__fastcall`, and `__vectorcall`, plus a C++ template wrapper case. Important symbols are forward-declared `struct Foo`, function declarations using different conventions, and pointer initializations that force the declarations to be formed. Dependencies/config: Win32/Win64, C and C++, optional `extern "C"`. Study note: `vectorcall` is stricter across targets here, and C++ template instantiation is used to surface incompleteness through a wrapper type.
