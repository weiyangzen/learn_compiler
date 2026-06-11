# Research: sources/llvm-project/clang/test/Format/error-unfound-files.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/error-unfound-files.cpp`
Purpose: ensures clang-format reports multiple missing input files. Symbols/config: nonexistent `a.c`, `b.c`. Deps/integration: CLI error aggregation. Risks/study: both filenames should surface, not just first failure.
