# Research: sources/llvm-project/clang/test/Parser/decltype-gh188014.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/decltype-gh188014.cpp`
- Purpose: regression test for malformed `decltype` containing an anonymous `union` fragment.
- Key details: a single broken declaration expects a precise cluster of parse errors and matching notes for `(` and `{`.
- Integration/risk/study notes: crash-prevention / recovery-quality test around `decltype` parsing.
