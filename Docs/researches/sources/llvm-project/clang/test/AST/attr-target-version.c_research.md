# Research: sources/llvm-project/clang/test/AST/attr-target-version.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-target-version.c`
AArch64-specific dump test for `target_version` and `target_clones`. It checks canonical feature-string normalization (`sve2-bitperm+sha2`, reordered `fp+lse+sha3`) and priority encoding (`+P0`...`+P7`), so it guards backend-facing attribute canonicalization rather than AST printing aesthetics.
