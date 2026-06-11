# Research: sources/llvm-project/clang/test/SemaCXX/cxx20-decomposition.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx20-decomposition.cpp`
Purpose: checks C++20 structured-binding capture category rules, especially how decomposed names behave when captured by copy or reference. Important symbols are `S`, tuple-like `tuple` with `std::tuple_size`/`tuple_element` specializations, and GH-specific ODR-use/capture regressions. Integration role is Sema coverage after C++20’s binding model changes; study the contrast between direct members, arrays, and tuple-like decomposition.
