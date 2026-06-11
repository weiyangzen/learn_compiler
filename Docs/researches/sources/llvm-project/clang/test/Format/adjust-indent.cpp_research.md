# Research: sources/llvm-project/clang/test/Format/adjust-indent.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/adjust-indent.cpp`
Purpose: checks partial-range formatting reindents surrounding code correctly. Symbols/config: one misformatted function, `-lines=2:2`. Deps/integration: clang-format incremental formatting. Risks/study: range formatting must preserve context indentation.
