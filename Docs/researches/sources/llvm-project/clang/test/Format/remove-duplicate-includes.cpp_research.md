# Research: sources/llvm-project/clang/test/Format/remove-duplicate-includes.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/remove-duplicate-includes.cpp`
Purpose: checks include sorting/dedup only within selected lines while leaving code formatting elsewhere. Symbols/config: duplicated `<a>/<b>` includes, `SortIncludes: true`. Deps/integration: include cleaner plus normal formatter. Risks/study: duplicate removal must preserve surrounding non-include content.
