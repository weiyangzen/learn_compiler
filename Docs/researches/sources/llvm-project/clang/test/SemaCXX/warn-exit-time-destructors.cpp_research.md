# Research: sources/llvm-project/clang/test/SemaCXX/warn-exit-time-destructors.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-exit-time-destructors.cpp`
Purpose: checks `-Wexit-time-destructors` for globals and local statics requiring nontrivial teardown. Important coverage includes arrays, references that should not warn, defaulted/constexpr destructors, and `[[clang::no_destroy]]` / `[[clang::always_destroy]]`; integration role is validating destructor-triviality analysis across C++11 vs C++20, with risk around constexpr destructor rules changing language-version behavior.
