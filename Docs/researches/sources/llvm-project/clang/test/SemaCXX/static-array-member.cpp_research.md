# Research: sources/llvm-project/clang/test/SemaCXX/static-array-member.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/static-array-member.cpp`
Positive test for incomplete static array members declared in-class and defined later with concrete extents, including a template form. Symbols `X0::array` and `X1<T,N>::array` ensure `sizeof(X0)` can be used in the out-of-class definition and that template static arrays instantiate correctly. Integration role is class static data-member declaration/definition handling.
