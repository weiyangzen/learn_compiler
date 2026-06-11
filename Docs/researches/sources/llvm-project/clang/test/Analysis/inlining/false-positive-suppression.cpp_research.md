# Research: sources/llvm-project/clang/test/Analysis/inlining/false-positive-suppression.cpp

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/false-positive-suppression.cpp`
Purpose: C++ coverage for the same suppression policy, especially around operator overloading, references, temporaries with cleanups, constructors, and placement new. Important symbols are `RefCount::operator->`, `References::Map`, `getSomeClass`, `returnNullReference`, the `Cleanups` namespace, and `Door`’s constructor dereferencing `ptr`. Dependency is the core checker with and without `SUPPRESSED`. Study note: this file is valuable for reference/lifetime-heavy suppression corner cases where the null source is hidden behind overloaded accessors or temporary destruction.
