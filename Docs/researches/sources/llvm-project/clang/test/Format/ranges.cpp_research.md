# Research: sources/llvm-project/clang/test/Format/ranges.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/ranges.cpp`
Purpose: tests byte-offset based formatting ranges. Symbols/config: two `-offset/-length` pairs across three lines. Deps/integration: offset-range parser. Risks/study: offset math differs from line-range math and is easy to regress.
