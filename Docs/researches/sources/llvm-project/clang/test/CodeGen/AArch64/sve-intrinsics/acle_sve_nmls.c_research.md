# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmls.c

Source group: `group-005137-68a54b961c49`
Grouped report: `Docs/researches/groups/group-005137-68a54b961c49_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmls.c`
- Purpose: Regression test for `svnmls*` negative multiply-subtract intrinsics.
- Important symbols/config: Covers `f16/f32/f64`, `_z/_m/_x`, and `_n_` scalar forms; checks `llvm.aarch64.sve.fnmls.*` and `fnmls.u.*`.
- Dependencies: `<arm_sve.h>`, SVE predicate conversion, scalar splat construction, `opt`, and FileCheck.
- Integration role: Ensures Clang preserves the subtract form and predication semantics while lowering both vector and vector-scalar ACLE entry points.
- Risks: The distinction from `nmla`/`nmsb` is mainly sign and accumulation order, making this a likely area for swapped-operand regressions; only floating types are covered.
- Study notes: The `_z` path again demonstrates explicit zeroing before the fused intrinsic, which is a recurring pattern for predicated arithmetic tests in this directory.
