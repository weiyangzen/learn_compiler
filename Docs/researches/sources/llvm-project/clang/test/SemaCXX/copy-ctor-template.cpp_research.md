# Research: sources/llvm-project/clang/test/SemaCXX/copy-ctor-template.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/copy-ctor-template.cpp`
Purpose: tests copy-constructor detection in class templates. `A(A<V, T>)` is only a forbidden copy constructor when the specialization matches the current type, while templated constructors in `B` must not count as copy constructors; the rvalue-returning `a()` case also checks non-const lvalue reference binding failure. Integration role is template-aware special-member classification.
