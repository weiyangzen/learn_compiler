# Research: sources/llvm-project/clang/test/CXX/class.access/class.protected/p1-cxx11.cpp

Source group: `group-005090-0fe4c5b0193b`
Grouped report: `Docs/researches/groups/group-005090-0fe4c5b0193b_research.md`

## `sources/llvm-project/clang/test/CXX/class.access/class.protected/p1-cxx11.cpp`
- Purpose: simple no-diagnostic regression showing protected special members in base `A` remain usable when constructing/copying/assigning derived `B`.
- Key symbols: `A` protected ctor/copy/dtor/assignment; `B : public A`; `test()` performs all operations.
- Dependencies / role / risks: Small C++11 access-control sanity check.
