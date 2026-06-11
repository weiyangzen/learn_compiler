# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_usdot.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_usdot.c`
Purpose: codegen test for unsigned-by-signed dot-product accumulation builtins `svusdot*`, gated by `+i8mm`. It covers vector-vector, vector-scalar (`_n_`), and lane-indexed forms, checking exact intrinsic selection and scalar splat lowering.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and target features `+sve +i8mm`; lane wrappers hardcode indices 0..3 and expect `llvm.aarch64.sve.usdot.lane.*`. Integration role is important because these builtins are feature-gated and ABI-sensitive. Risks: scalar form depends on current explicit `insertelement`/`shufflevector` splat lowering, and lane tests are brittle if constant handling changes.
