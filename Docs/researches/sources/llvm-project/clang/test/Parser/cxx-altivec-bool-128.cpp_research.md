# Research: sources/llvm-project/clang/test/Parser/cxx-altivec-bool-128.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-altivec-bool-128.cpp`
Purpose: C++ version of the `vector bool __int128` target-feature diagnostics. Compared with C, it additionally requires extended Altivec support for plain `__vector __int128` forms and still enforces the VSX/POWER10 requirement for `__vector bool`. Integration role is target-feature-sensitive vector parsing in C++ mode.
