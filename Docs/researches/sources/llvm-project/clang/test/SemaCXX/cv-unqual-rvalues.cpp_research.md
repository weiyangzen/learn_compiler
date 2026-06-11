# Research: sources/llvm-project/clang/test/SemaCXX/cv-unqual-rvalues.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cv-unqual-rvalues.cpp`
Purpose: verifies that non-class rvalues are not treated as cv-qualified for reference binding. The file feeds `const int` values produced by casts, `va_arg`, and non-type template parameters into `g(T_&)`, which must fail because the expressions are prvalues. Integration role is type-adjustment correctness for scalar prvalues.
