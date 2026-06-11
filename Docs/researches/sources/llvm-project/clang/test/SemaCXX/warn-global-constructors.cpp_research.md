# Research: sources/llvm-project/clang/test/SemaCXX/warn-global-constructors.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-global-constructors.cpp`
Purpose: validates `-Wglobal-constructors` and paired global-destructor warnings for globals whose initialization/teardown is nontrivial or order-sensitive. Important symbols cover scalar initialization, aggregates, arrays, local statics, reference members, unnamed bitfields, and C++20 constexpr-dtor differences; this integrates constant-initialization analysis, copy elision recognition, and destructor triviality, with study value as a map of what Clang considers avoidable vs unavoidable global init.
