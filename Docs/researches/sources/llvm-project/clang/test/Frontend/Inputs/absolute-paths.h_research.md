# Research: sources/llvm-project/clang/test/Frontend/Inputs/absolute-paths.h

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/Inputs/absolute-paths.h`
Purpose: fixture that triggers missing-return warning. Symbols/config: `int f(void)` without return. Deps/integration: included by `absolute-paths.c` to test path rendering. Risks/study: warning source must be attributed to included file.
