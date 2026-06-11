# Research: sources/llvm-project/clang/test/Parser/cxx-typeof.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-typeof.cpp`
- Purpose: GNU `typeof` / `__typeof` parsing in C++ with one mode-sensitive member access case.
- Key items: `typeof pi[x] y;`, `__typeof(S::i) foo();`.
- Role / risks / notes: checks extension behavior and pre-C++11 rejection of non-static member access in type context.
