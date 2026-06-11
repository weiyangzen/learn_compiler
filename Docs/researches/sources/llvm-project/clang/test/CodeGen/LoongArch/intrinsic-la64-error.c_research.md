# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la64-error.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la64-error.c`
- Purpose: LA64 negative test for missing feature requirements and invalid builtin arguments.
- Important symbols/integration: `FEATURE_CHECK` block for 32-bit-only, FPU, and `frecipe`-gated builtins; range/constness checks for `cacop_d`, CSR ops, `lddir_d`, `ldpte_d`, and FCSR builtins. Risk: like the LA32 error file, this is diagnostic-contract heavy.
