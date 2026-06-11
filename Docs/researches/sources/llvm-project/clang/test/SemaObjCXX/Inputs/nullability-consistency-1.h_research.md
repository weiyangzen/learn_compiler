# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-1.h

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-1.h`
Top-level nullability consistency input for raw pointers, member pointers, inline definitions, and templated typedef layering, plus inclusion of the next companion header. The key study point is declarator-level completeness: use sites like `int *other = ptr;` should not retrigger warnings.
