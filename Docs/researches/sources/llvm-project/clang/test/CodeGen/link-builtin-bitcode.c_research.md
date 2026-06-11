# Research: sources/llvm-project/clang/test/CodeGen/link-builtin-bitcode.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/link-builtin-bitcode.c`
Purpose: checks AMDGPU builtin bitcode linking merges functions/globals and retargets attributes to the current `target-cpu`. Important symbols are `no_attr`, `attr_in_target`, `attr_not_in_target`, `attr_incompatible`, and global `x`, with checks on merged `target-features`. Dependencies are AMDGCN target, builtin bitcode linking, per-function `target(...)` attrs, and CPU retargeting. Integration role: protects device-library linking semantics and feature reconciliation. Risk/study note: “compatible”, “extend”, and “incompatible” functions intentionally produce different post-link feature sets.
