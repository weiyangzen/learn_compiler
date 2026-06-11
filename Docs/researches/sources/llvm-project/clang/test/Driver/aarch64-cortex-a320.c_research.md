# Research: sources/llvm-project/clang/test/Driver/aarch64-cortex-a320.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a320.c`
Purpose: tests that `cortex-a320` is rejected for 32-bit Arm but accepted for AArch64. Important checks are the unsupported `-mcpu` diagnostic and successful `-target-cpu cortex-a320` on AArch64. Risk/study: target-family filtering, not feature semantics.
