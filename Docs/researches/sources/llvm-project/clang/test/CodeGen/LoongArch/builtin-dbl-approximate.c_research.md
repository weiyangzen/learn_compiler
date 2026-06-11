# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/builtin-dbl-approximate.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/builtin-dbl-approximate.c`
- Purpose: validates approximate double-precision reciprocal and reciprocal-square-root builtins lower to LoongArch LLVM intrinsics when `+d,+frecipe` are enabled.
- Important symbols/integration: `__builtin_loongarch_frecipe_d`, `__builtin_loongarch_frsqrte_d`, aliases `__frecipe_d`/`__frsqrte_d`, and intrinsics `llvm.loongarch.frecipe.d` / `frsqrte.d`. Study note: tight mapping test; failures usually indicate builtin declaration/feature gating issues.
