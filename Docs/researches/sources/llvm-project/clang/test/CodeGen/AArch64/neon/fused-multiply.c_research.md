# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon/fused-multiply.c

Source group: `group-005111-97a54b92f71c`
Grouped report: `Docs/researches/groups/group-005111-97a54b92f71c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/fused-multiply.c`

- Purpose: targeted CodeGen test for AArch64/Arm NEON fused multiply-accumulate wrappers `vfmaq_f32` and `vfmaq_f64`, specifically the paths that lower through the NEON builtin family noted in the file comments and are compatible with ClangIR coverage.
- Important configuration: `// REQUIRES: aarch64-registered-target || arm-registered-target` gates the test on target availability. The `RUN:` lines exercise three pipelines: normal Clang-to-LLVM IR, ClangIR-to-LLVM IR, and ClangIR textual emission. `opt -passes=mem2reg,sroa` canonicalizes output before `FileCheck`.
- Important symbols:
  - `test_vfmaq_f32(float32x4_t a, float32x4_t b, float32x4_t c)`
  - `test_vfmaq_f64(float64x2_t a, float64x2_t b, float64x2_t c)`
  - Expected LLVM intrinsics: `@llvm.fma.v4f32` and `@llvm.fma.v2f64`
  - Expected CIR op: `cir.call_llvm_intrinsic "fma"`
- Dependencies: includes `<arm_neon.h>` for ACLE vector types and wrapper intrinsics. Depends on Clang builtin lowering, LLVM IR intrinsic naming, CIR emission, `opt`, and `FileCheck`.
- Integration role: this is a regression/spec conformance test tying ACLE NEON wrapper semantics to backend-visible IR. It also acts as a parity check between direct LLVM emission and ClangIR lowering for these vector FMA forms.
- Notable implementation detail: the LLVM checks intentionally verify a chain of `bitcast`s through integer and byte vectors before the final `llvm.fma` call. That means the test is asserting not just “uses FMA” but the current ABI/representation-preserving lowering shape.
- Risks:
  - High brittleness: the checked `bitcast` sequence is very specific and may fail on harmless canonicalization changes.
  - Narrow coverage: only `f32`/`f64` vector quad wrappers are covered here; comments explicitly say this is a subset of broader NEON coverage.
  - CIR coverage is coarse: CIR checks only confirm an `fma` intrinsic call, not the full operand-shaping sequence seen in LLVM checks.
- Study notes: read this as a “wrapper lowers to LLVM FMA intrinsic” test, with extra emphasis on current vector representation handling. The comments documenting origin and ACLE section mapping are important for tracing why these two functions exist in this file.
