# Research: sources/llvm-project/clang/test/Frontend/aarch64-target-cpu.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/aarch64-target-cpu.c`
Purpose: smoke test for accepted AArch64 CPU names. Symbols/config: many `-target-cpu` RUN lines, `expected-no-diagnostics`. Deps/integration: target CPU name table. Risks/study: catches accidental removal/renaming of supported CPUs.
