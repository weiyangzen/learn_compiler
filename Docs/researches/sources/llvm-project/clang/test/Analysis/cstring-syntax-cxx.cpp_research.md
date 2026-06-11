# Research: sources/llvm-project/clang/test/Analysis/cstring-syntax-cxx.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/cstring-syntax-cxx.cpp`
No-crash syntax test for the cstring checker in C++ contexts. It covers operator overload declarations and a user-defined `strncat` with a nonstandard signature so the checker does not assume every matching name is the libc function.
