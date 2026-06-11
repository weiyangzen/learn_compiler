# Research: sources/llvm-project/clang/test/Parser/cxx-extra-virtual-specifiers.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-extra-virtual-specifiers.cpp`
- Purpose: rejects `override` outside class definitions and checks fix-it removal.
- Key items: `A::foo`, free functions `f1`, `f2`, local declaration in `test()`.
- Role / risks / notes: narrow virtual-specifier placement test with parseable-fixit output.
