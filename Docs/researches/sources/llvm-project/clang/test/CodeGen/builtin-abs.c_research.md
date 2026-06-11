# Research: sources/llvm-project/clang/test/CodeGen/builtin-abs.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-abs.c`
Purpose: verifies builtin absolute-value functions lower to LLVM `llvm.abs.*` intrinsics with the poison-on-overflow flag set true. `absi`, `absl`, and `absll` cover `int`, `long`, and `long long`. Integration role: ensures builtins map to canonical IR instead of open-coded control flow. Risk/study note: both `long` and `long long` happen to use `i64` on the chosen target.
