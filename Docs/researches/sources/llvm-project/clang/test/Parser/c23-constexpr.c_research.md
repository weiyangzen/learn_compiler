# Research: sources/llvm-project/clang/test/Parser/c23-constexpr.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/c23-constexpr.c`
Purpose: early C23 parser/sema test for `constexpr` in C. It checks that `constexpr` is recognized with pre-C2x compatibility warnings, rejects use in array bounds and with `_Atomic`, and diagnoses combinations like `static constexpr` at file scope. Integration role is new-keyword rollout behavior.
