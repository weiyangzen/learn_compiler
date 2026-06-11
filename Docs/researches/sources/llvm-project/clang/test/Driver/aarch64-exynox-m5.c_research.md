# Research: sources/llvm-project/clang/test/Driver/aarch64-exynox-m5.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-exynox-m5.c`
Purpose: same pattern as M4 for `exynos-m5`: `-mcpu` implies `+v8.2a`, `-mtune` stays generic. Risk/study: protects CPU feature table correctness.
