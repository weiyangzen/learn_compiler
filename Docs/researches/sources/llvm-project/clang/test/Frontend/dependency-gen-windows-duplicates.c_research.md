# Research: sources/llvm-project/clang/test/Frontend/dependency-gen-windows-duplicates.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/dependency-gen-windows-duplicates.c`
Purpose: Windows-only regression preventing duplicate depfile entries differing only by case/separators. Symbols/config: includes `SubDir/X.h`, `subdir/x.h`, `<x.h>`. Deps/integration: Windows path normalization in depfile emission. Risks/study: case-insensitive dedup is essential for stable builds.
