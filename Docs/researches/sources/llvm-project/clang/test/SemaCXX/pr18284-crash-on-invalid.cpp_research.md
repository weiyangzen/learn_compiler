# Research: sources/llvm-project/clang/test/SemaCXX/pr18284-crash-on-invalid.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pr18284-crash-on-invalid.cpp`
Invalid out-of-class “constructor-like” definitions `A::RunTest()` are intentionally malformed; subsequent `new C` in composition and inheritance cases used to crash. Integration is error recovery in class member definition parsing plus later `new` analysis.
