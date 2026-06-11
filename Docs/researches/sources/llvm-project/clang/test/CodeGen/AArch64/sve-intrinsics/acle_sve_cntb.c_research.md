# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntb.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntb.c`
- Purpose: scalar CodeGen test for `svcntb()` and `svcntb_pat(...)`, proving both runtime vector-length queries and pattern-enum lowering/constant folding.
- Important symbols/config: `MODE_ATTR` is SME-aware; bare `svcntb()` lowers to `llvm.vscale.i64()` shifted left by 4, while `svcntb_pat` either folds to constants for small fixed patterns or lowers to `llvm.aarch64.sve.cntb(i32 imm)`.
- Integration, dependencies, risks, study notes: depends only on `<arm_sve.h>` and pattern enums such as `SV_POW2`, `SV_VL1..SV_VL256`, `SV_MUL3`, `SV_MUL4`, `SV_ALL`; the main thing to study is exactly which enums are constant-folded versus passed through as immediate pattern codes.
