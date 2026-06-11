# Research: sources/llvm-project/clang/test/Driver/aarch64-exynox-m4.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-exynox-m4.c`
Purpose: CPU mapping test for `exynos-m4`, notable because `-mcpu` should also imply `+v8.2a` while `-mtune` should not. Risk/study: catches accidental leakage of architecture features from tune-only mode.
