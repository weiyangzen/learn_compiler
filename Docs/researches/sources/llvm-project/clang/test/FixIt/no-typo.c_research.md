# Research: sources/llvm-project/clang/test/FixIt/no-typo.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/no-typo.c`
Purpose: confirms `-fno-spell-checking` disables typo correction. Symbols/config: `Point` vs `point`. Deps/integration: diagnostic option gating. Risks/study: prevents hidden suggestions when spell-checking is off.
