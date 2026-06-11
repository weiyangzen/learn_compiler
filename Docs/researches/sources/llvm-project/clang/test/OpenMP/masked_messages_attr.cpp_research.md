# Research: sources/llvm-project/clang/test/OpenMP/masked_messages_attr.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_messages_attr.cpp`
Attribute-syntax twin of `masked_messages.cpp`, using `[[omp::directive(...)]]` instead of pragmas. It validates that the same clause, nesting, and structured-block diagnostics are shared across pragma and C++ attribute entry points. Integration-wise it guards the attribute parser/sema bridge; risk is mostly duplication drift if pragma and attribute implementations diverge.
