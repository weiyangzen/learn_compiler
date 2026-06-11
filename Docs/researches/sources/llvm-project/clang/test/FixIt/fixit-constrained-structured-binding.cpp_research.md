# Research: sources/llvm-project/clang/test/FixIt/fixit-constrained-structured-binding.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-constrained-structured-binding.cpp`
Regression for invalid constrained `auto` on structured bindings in C++20. It expects the fix-it to delete the concept-constrained prefix (`UnaryC`, `BinaryC<int>`, `BinaryC<T>`) while leaving the structured binding intact. Study note: this is a syntactic restriction test rather than concept semantics.
