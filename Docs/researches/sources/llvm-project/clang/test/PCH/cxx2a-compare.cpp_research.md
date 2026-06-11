# Research: sources/llvm-project/clang/test/PCH/cxx2a-compare.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx2a-compare.cpp`
Purpose: C++20 spaceship operator regression using the local `std-compare.h` model through PCH. Important symbols are constexpr `foo()`, inline `bar(int)`, struct `X` with friend `<=>`, and `baz(int)` using `<`. Dependencies/integration: three-way comparison parsing, rewritten relational operators, constexpr evaluation, and imported comparison category types. Risk/study note: good end-to-end sanity test for compare-category support without libc++.
