# Research: sources/llvm-project/clang/test/CXX/class/class.nest/p1-cxx0x.cpp

Source group: `group-005091-a23cde9996d7`
Grouped report: `Docs/researches/groups/group-005091-a23cde9996d7_research.md`

## `sources/llvm-project/clang/test/CXX/class/class.nest/p1-cxx0x.cpp`
Purpose: C++11-only test for nested-class access to enclosing members in unevaluated `sizeof` contexts. Symbols/config: `Outer::Inner` references `x`, `sx`, and `f`; only `sizeof(f)` is expected to fail because it would require calling a non-static member without an object. Integration/risk/study: regression boundary is the C++03 vs C++11 rule relaxation; good study note is that data-member lookup is permitted here, but member-function names still trigger call semantics.
