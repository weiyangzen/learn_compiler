# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/align.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/align.c`
- Purpose: checks default global/string alignment choices on LoongArch32 and LoongArch64.
- Important symbols/integration: globals `s1`-`s4`, `a`-`h`, and `struct H h`; the checks assert explicit `align` values on constants and globals. Study note: this is a simple data-layout smoke test, useful when target datalayout defaults change.
