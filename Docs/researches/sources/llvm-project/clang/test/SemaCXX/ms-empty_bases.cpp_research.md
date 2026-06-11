# Research: sources/llvm-project/clang/test/SemaCXX/ms-empty_bases.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-empty_bases.cpp`
- `Purpose / integration`: Attribute applicability test for `__declspec(empty_bases)`.
- `Key points`: It is accepted on classes, warned on enums/variables/typedefs/lambdas, and rejected if given arguments. Pure attribute parsing/diagnostic coverage.
