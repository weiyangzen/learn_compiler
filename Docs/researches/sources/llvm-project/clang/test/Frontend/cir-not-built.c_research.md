# Research: sources/llvm-project/clang/test/Frontend/cir-not-built.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/cir-not-built.c`
Purpose: ensures `-emit-cir` gives a clean error when Clang lacks CIR support. Symbols/config: `UNSUPPORTED: cir-support`. Deps/integration: feature-gated frontend mode check. Risks/study: negative capability path should not crash.
