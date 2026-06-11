# Research: sources/llvm-project/clang/test/SemaCXX/zero-length-arrays.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/zero-length-arrays.cpp`
Regression for zero-length arrays as class members and their interaction with special members. `Bar` contains multiple zero-length `Foo` arrays, so copy construction becomes implicitly deleted in newer modes because `Foo`’s copy ctor is inaccessible. The C++20 namespace adds a separate overload-resolution regression.
