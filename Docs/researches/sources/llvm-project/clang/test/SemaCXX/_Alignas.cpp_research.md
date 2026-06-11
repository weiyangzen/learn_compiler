# Research: sources/llvm-project/clang/test/SemaCXX/_Alignas.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/_Alignas.cpp`
Checks `_Alignas` parsing in C++ as an extension and normal C behavior. It covers declaration ordering, use on types in casts (ignored), struct members, and invalid use on function parameters; risk is parser ambiguity and consistency of ignored-attribute diagnostics.
