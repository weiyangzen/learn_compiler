# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_acle.c

Source group: `group-005122-60d281e70e6b`
Grouped report: `Docs/researches/groups/group-005122-60d281e70e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_acle.c`
Purpose: tests `svacle`, the absolute-compare-less-or-equal ACLE builtin for floating-point SVE vectors.

Important symbols/configuration: `test_svacle_f16/f32/f64` and scalar `_n_f32/_n_f64`. Checks show that Clang lowers `svacle(a, b)` by reversing operands into `llvm.aarch64.sve.facge(b, a)` rather than using a distinct “less-or-equal” intrinsic. Scalar forms splat the scalar and still reverse compare ordering.

Dependencies: `<arm_sve.h>` and the usual AArch64 SVE codegen test harness.

Integration role: validates semantic rewriting in Clang builtin lowering, not just direct name-to-intrinsic mapping.

Risks: this file’s main failure mode is operand reversal. A naïve implementation could emit `facge(op1, op2)` and silently change meaning. Because the intrinsic family is reused, IR can look superficially correct while being semantically inverted.

Study notes: this is the clearest visible example of ACLE front-end lowering through operand transformation instead of one-to-one intrinsic selection.
