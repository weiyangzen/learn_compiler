# Research: sources/llvm-project/clang/test/Sema/warn-default-const-init-crash.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-default-const-init-crash.c`
- Purpose: crash regression for invalid self-embedding struct definitions.
- Important symbols: `struct GH140887 { struct GH140887 s; }`.
- Dependencies/integration: plain `-verify`; expects incomplete-type note plus field error.
- Risks/study notes: this is robustness-only; the important invariant is “diagnose cleanly, do not recurse/overflow”.
