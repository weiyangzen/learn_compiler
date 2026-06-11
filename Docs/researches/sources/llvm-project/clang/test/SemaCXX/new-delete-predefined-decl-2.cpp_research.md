# Research: sources/llvm-project/clang/test/SemaCXX/new-delete-predefined-decl-2.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/new-delete-predefined-decl-2.cpp`
- `Purpose / integration`: Regression ensuring built-in global delete declarations are available for explicit calls.
- `Key points`: Unqualified `operator delete(ptr)` and qualified `::operator delete[](ptr)` should both be accepted depending on macro path. Tiny semantic availability test.
