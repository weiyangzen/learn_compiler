# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-user-defined-literals.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-user-defined-literals.cpp`
Purpose: C++20 numeric and chrono user-defined literal tests, including class-template literal operator interactions. Important symbols are `chrono::day/year` operators `d` and `y`, plus `ignore_class_udl_for_numeric_literals` templates that ensure numeric literal parsing ignores class NTTP literal operators in specified cases. Integration role is literal lookup and numeric tokenization coverage.
