# Research: sources/llvm-project/clang/test/Sema/MicrosoftCompatibility.cpp

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/MicrosoftCompatibility.cpp`
Purpose: C++ counterpart to MS-compat cases that should stay stricter than C. Important symbols are the bad old-style declaration `int foo(xxx);`, invalid `__uptr` on a pointer-to-member, and the `typedef int inline Foo1(int);` family. Role: documents the language-mode split where function-type typedef inline syntax is tolerated in C MS mode but not in C++.
