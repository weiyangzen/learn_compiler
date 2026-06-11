# Research: sources/llvm-project/clang/test/Sema/attr-target-loongarch.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-target-loongarch.c`
Purpose: target-attribute diagnostics for LoongArch, where function multiversioning is unsupported and feature/CPU strings are tightly validated. It checks `target("default")`, invalid `arch=`, unsupported `+/-feature` syntax, duplicate `arch=`, and bad `tune=` CPU names; ABI relevance is target-feature parsing only.
