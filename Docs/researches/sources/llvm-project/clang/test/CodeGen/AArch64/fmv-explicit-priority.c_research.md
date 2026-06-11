# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fmv-explicit-priority.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-explicit-priority.c`
Purpose: tests explicit FMV `priority=` ordering and propagation of priority metadata into IR.
Important symbols/configuration: `foo` versions with `lse;priority=30`, `aes;priority=20`, `sve;priority=10`, and `default`; `bar` with `target_clones("sme;priority=3", "bti;priority=2", "mops;priority=1", "default")`.
Dependencies/integration role: verifies resolver ordering follows declared priority rather than inferred feature priority, and that emitted attributes carry `"fmv-features"="P...,feature"` markers plus target-feature expansions.
Risks/study notes: combines two contracts in one file: dispatch order and metadata spelling. Good study file for explicit-priority semantics because the chosen features have very different natural dependency shapes.
