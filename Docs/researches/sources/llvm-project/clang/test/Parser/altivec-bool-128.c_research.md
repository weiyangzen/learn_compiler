# Research: sources/llvm-project/clang/test/Parser/altivec-bool-128.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/altivec-bool-128.c`
Purpose: target-gated parser diagnostics for `vector bool __int128` forms in C. It enumerates many spelling variants and expects errors about requiring VSX/POWER10 support and rejecting signed/unsigned with `__vector bool`. Integration role is target-feature-sensitive type parsing.
