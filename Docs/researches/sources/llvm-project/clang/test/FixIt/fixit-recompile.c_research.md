# Research: sources/llvm-project/clang/test/FixIt/fixit-recompile.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-recompile.c`
Purpose: tests `-fixit-recompile` on C `_Complex` default-type insertion and interaction with `-fix-only-warnings`. Symbols/config: `_Complex cd;`. Deps/integration: preprocessor output checked after temporary rewrite. Risks/study: verifies warning-fix path works even when recompiling with `-E`.
