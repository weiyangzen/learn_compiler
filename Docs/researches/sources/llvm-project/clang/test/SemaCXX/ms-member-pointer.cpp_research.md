# Research: sources/llvm-project/clang/test/SemaCXX/ms-member-pointer.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-member-pointer.cpp`
- `Purpose / integration`: Minimal regression for dependent member-pointer types under MS ABI in C++26 and delayed template parsing.
- `Key points`: `A<class>::f(void (A::*)())` must parse and instantiate without diagnostics. This is a tight parser/sema compatibility check.
