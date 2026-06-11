# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-post-quantum-crypto-error.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-post-quantum-crypto-error.c`
Purpose: checks that post-quantum/future-vector crypto builtins are gated off when `future-vector` is absent. Important symbols are `__builtin_altivec_vmulhsh`, `__builtin_altivec_vmulhuh`, and the overloaded wrapper `vec_mulh`, which becomes ambiguous without the feature-specific overloads. Role: ties target-feature gating to overload surface.
