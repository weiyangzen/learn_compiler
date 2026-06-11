# Research: sources/llvm-project/clang/test/SemaCXX/member-expr-anonymous-union.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-expr-anonymous-union.cpp`
- `Purpose / integration`: Regression coverage for member access through anonymous unions in bases and templates.
- `Key points`: `B : A` accesses inherited anonymous-union member `y`; template `f<X>()` references global `y.y` where `y` is from an anonymous union member in `struct x`. This is mainly name lookup / field injection validation.
