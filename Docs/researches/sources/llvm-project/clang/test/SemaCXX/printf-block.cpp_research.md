# Research: sources/llvm-project/clang/test/SemaCXX/printf-block.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/printf-block.cpp`
Format-checking test for variadic blocks annotated with `__format__(printf,2,3)`. It ensures normal `%s/%d` cases pass and non-POD / wrong-type arguments diagnose appropriately, with C++03 vs C++11 wording differences. Integration is block-type format checking.
