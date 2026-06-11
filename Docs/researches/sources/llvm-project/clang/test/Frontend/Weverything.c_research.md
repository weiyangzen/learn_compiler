# Research: sources/llvm-project/clang/test/Frontend/Weverything.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/Weverything.c`
Purpose: regression that `-pedantic-errors` does not upgrade unrelated `-Weverything` warnings. Symbols/config: signed/unsigned compare in `f0`. Deps/integration: diagnostic severity layering. Risks/study: warning-group interactions can silently change build behavior.
