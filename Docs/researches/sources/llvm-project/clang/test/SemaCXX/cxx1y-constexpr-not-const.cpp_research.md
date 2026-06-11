# Research: sources/llvm-project/clang/test/SemaCXX/cxx1y-constexpr-not-const.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1y-constexpr-not-const.cpp`
Purpose: tracks the C++14 rule change that non-static `constexpr` member functions are no longer implicitly `const`. Important symbols are the two `X::f` declarations at lines annotated in comments. Dependencies are dialect-sensitive member function type rules and redeclaration matching. Integration role: ensures pre-C++14 mode warns about the coming behavior change, while C++14 mode diagnoses the declarations as conflicting. Study note: this is a transitional-compatibility test more than a language feature test.
