# Research: sources/llvm-project/clang/test/SemaCXX/new-delete-0x.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/new-delete-0x.cpp`
- `Purpose / integration`: C++11 parsing/semantic test for attributes and lambdas inside `new`/`delete` syntax.
- `Key points`: `good_news` places `[]` attributes in valid positions in array-new declarators; `bad_news` places lambda expressions where only attributes or constant bounds are allowed; `delete []{...}()` confirms `delete[]` always parses as array delete. This is mainly grammar-boundary coverage.
