# Research: sources/llvm-project/clang/test/Sema/MicrosoftExtensions.cpp

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/MicrosoftExtensions.cpp`
Purpose: C++ MS-extension coverage for pointer attributes and overload/template interactions. Important symbols are `test_ptr_comparison`, template `bad`, and template `f` instantiated from `g` and `h`. Role: ensures `__ptr32`/`__ptr64` affect size and compatibility where allowed, but are still rejected on non-pointer template parameters.
