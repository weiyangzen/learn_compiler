# Research: sources/llvm-project/clang/test/SemaCXX/access-member-pointer.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/access-member-pointer.cpp`
Regression for access control when casting a member function pointer through a private base. `B::foo()` can form the cast internally; `bar()` cannot.
