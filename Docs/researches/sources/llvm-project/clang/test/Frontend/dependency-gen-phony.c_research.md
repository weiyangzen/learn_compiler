# Research: sources/llvm-project/clang/test/Frontend/dependency-gen-phony.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/dependency-gen-phony.c`
Purpose: tests `-MP` phony target emission for extra depfile entries, stdin input, and Darwin SDK noise. Symbols/config: `-Xclang -fdepfile-entry=...`, `Inputs/empty.h`. Deps/integration: dependency emitter. Risks/study: phony targets should be emitted for dependencies, not the source target itself.
