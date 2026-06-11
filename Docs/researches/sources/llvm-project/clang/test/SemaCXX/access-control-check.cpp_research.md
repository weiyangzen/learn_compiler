# Research: sources/llvm-project/clang/test/SemaCXX/access-control-check.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/access-control-check.cpp`
Focuses on general access checking, including inherited private members and access checks during substitution into default arguments. `GH83608` and `GH62444` are the interesting modern cases where constructor accessibility must be checked in the right context.
