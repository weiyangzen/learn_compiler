# Research: sources/llvm-project/clang/test/SemaCXX/ms-no-rtti-data.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-no-rtti-data.cpp`
- `Purpose / integration`: Diagnostic test for `/GR-`-style no-RTTI-data mode under MSVC diagnostics format.
- `Key points`: Warns on `dynamic_cast` to derived / `void*` and on polymorphic `typeid` uses (`*b`, references), but not on non-polymorphic `typeid(int)` or pointer expressions. Integration role is user warning surface when RTTI metadata emission is disabled.
