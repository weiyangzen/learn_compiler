# Research: sources/llvm-project/clang/test/Format/dry-run-warning.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/dry-run-warning.cpp`
Purpose: tests dry-run warning emission differences for filename input vs stdin and already-formatted vs unformatted JSON. Symbols/config: generated `%t.json`, `CHECK2` warning only in file-path mode. Deps/integration: format/no-format detection and reporting. Risks/study: stdin lacks filename context, so warning policy differs.
