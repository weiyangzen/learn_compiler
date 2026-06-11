# Research: sources/llvm-project/clang/test/SemaCXX/ms-initlist-narrowing.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-initlist-narrowing.cpp`
- `Purpose / integration`: Microsoft-compatibility narrowing diagnostics for list initialization.
- `Key points`: Global `int ai[] = {1, 2.0}` and aggregate `Agg<float>{...}` cases distinguish constant-expression and non-constant-expression narrowing. It pins the wording and severity under MS extensions.
