# Research: sources/llvm-project/clang/test/Format/fail-on-incomplete.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/fail-on-incomplete.cpp`
Purpose: checks `-fail-on-incomplete-format` exits nonzero on syntactically incomplete input. Symbols/config: `int a(`. Deps/integration: parser recovery and tool exit status. Risks/study: distinguishes partial formatting from accepted-but-incomplete input.
