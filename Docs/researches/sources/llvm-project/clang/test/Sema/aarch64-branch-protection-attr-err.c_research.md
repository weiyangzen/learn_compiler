# Research: sources/llvm-project/clang/test/Sema/aarch64-branch-protection-attr-err.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-branch-protection-attr-err.c`
Purpose: validates parsing of `target("branch-protection=...")` strings. Important cases include bad tokens (`foo`, `bkey`), empty components around `+`, and invalid ordering/placement of `leaf`. Role: attribute-string grammar coverage for AArch64 hardening options.
