# Research: sources/llvm-project/clang/test/FixIt/fixit-punctuator-spelling.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-punctuator-spelling.cpp`
Purpose: verifies missing `:` after `case` gets a direct punctuator fix-it. Symbols/config: `switch`, `case 1`. Deps/integration: parser token expectation diagnostics. Risks/study: simplest spelling correction; useful as baseline for punctuator insertions.
