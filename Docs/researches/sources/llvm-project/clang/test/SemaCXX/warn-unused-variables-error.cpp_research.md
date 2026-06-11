# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-variables-error.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-variables-error.cpp`
Negative test that primary semantic errors (undeclared identifier, undefined template instantiation) are still emitted correctly in the presence of `-Wunused-variable`. It guards against warning passes obscuring or reordering hard errors.
