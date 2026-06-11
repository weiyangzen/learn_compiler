# Research: sources/llvm-project/clang/test/FixIt/fixit-defaulted-comparison.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-defaulted-comparison.cpp`
Purpose: ensures defaulted comparison operators missing `const` get fix-its in C++23. Symbols/config: `std::partial_ordering`, `operator<=>`, `operator==`. Deps/integration: comparison synthesis rules in Sema. Risks/study: insertion points differ for three-way vs equality operators.
