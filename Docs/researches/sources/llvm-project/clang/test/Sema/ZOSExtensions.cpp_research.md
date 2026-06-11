# Research: sources/llvm-project/clang/test/Sema/ZOSExtensions.cpp

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/ZOSExtensions.cpp`
Purpose: regression suite for z/OS pointer-size qualifiers under `-fzos-extensions` and without it. Important symbols are many invalid `__ptr32` placements, function overloading between `int *__ptr32` and `int *`, bad typedefs, and simple pointer expressions in `func2`. Role: tests parser placement rules, type equivalence, and the fact that `__ptr32` does not create an overload-distinguishing type on its own.
