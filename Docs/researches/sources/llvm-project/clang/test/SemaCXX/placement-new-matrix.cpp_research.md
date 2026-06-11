# Research: sources/llvm-project/clang/test/SemaCXX/placement-new-matrix.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/placement-new-matrix.cpp`
Matrix-extension placement-new test: overloaded `operator new` taking matrix types should accept whole matrices or scalar elements, but reject single-subscript matrix expressions. Dependencies are `-fenable-matrix` and `matrix_type` attributes. Integration is matrix subscript semantics and overload matching.
