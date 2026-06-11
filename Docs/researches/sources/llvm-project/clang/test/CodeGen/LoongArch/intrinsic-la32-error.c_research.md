# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la32-error.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la32-error.c`
- Purpose: negative and feature-gating tests for LoongArch32 builtins/intrinsics.
- Important symbols/integration: `FEATURE_CHECK` block asserting 64-bit-only builtins reject LA32, plus many range/constness diagnostic tests for `cacop_w`, `dbar`, `ibar`, `break`, `movfcsr2gr`, `movgr2fcsr`, CSR ops, and undeclared `__rdtime_d`. Risk: these tests pin exact diagnostic wording and numeric bounds, so frontend validation changes must be intentional.
