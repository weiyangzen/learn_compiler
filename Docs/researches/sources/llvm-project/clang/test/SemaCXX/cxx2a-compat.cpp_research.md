# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-compat.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-compat.cpp`
Purpose: C++17-vs-C++20 compatibility warnings for behavior changes around aggregates, UTF-8 literals, `explicit(bool)`, and `consteval` as a keyword. Important symbols are `A/B` aggregate examples, `u8` literal conversions, `explicit(C)(int)`, and `auto l = []() consteval {};`. Integration role is transition-warning coverage; risk is keeping feature-test macro behavior aligned with language mode.
