# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2_cvtnt.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2_cvtnt.c`
- Purpose: Tests SVE2.2/SME2.2 floating conversion intrinsics: narrowing top-half forms `svcvtnt_*`, `svcvtxnt_*` and widening/lower-half forms `svcvtlt_*`.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2,A3,A4)` handles 4-part names; `MODE_ATTR` becomes `__arm_streaming` under SME. Only `_z` forms are present in this file.
- Dependencies: `<arm_sve.h>`, AArch64 `+sve2p2` or `+sme2p2`, and direct `FileCheck` on `-O1` IR. Narrow predicates require `llvm.aarch64.sve.convert.from.svbool.*`.
- Integration role: Validates frontend mapping to `fcvtnt.z.*`, `fcvtxnt.z.*`, and `fcvtlt.*` intrinsics, including correct inactive handling: explicit `inactive` for `cvtnt/cvtxnt`, zero-initialized inactive lanes for `cvtlt`.
- Risks: Coverage is narrow: only visible type pairs `f16<-f32`, `bf16<-f32`, `f32<-f64`, `f32<-f16`, and `f64<-f32`; no `_m`/`_x` variants or diagnostics are checked here.
- Study notes: The file clearly shows predicate width contraction rules: `svbool_t` is narrowed to `nxv4i1` for 32-bit lanes and `nxv2i1` for 64-bit lanes before calling the LLVM intrinsics.
