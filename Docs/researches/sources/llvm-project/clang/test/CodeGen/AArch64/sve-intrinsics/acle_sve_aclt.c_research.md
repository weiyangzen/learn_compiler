# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_aclt.c

Source group: `group-005122-60d281e70e6b`
Grouped report: `Docs/researches/groups/group-005122-60d281e70e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_aclt.c`
Purpose: tests `svaclt`, absolute-compare-less-than for floating-point SVE vectors.

Important symbols/configuration: `test_svaclt_f16/f32/f64` and scalar `_n_f32/_n_f64`. FileCheck asserts lowering to `llvm.aarch64.sve.facgt` with operands reversed (`op2`, `op1`), then widening the predicate back to `svbool_t`.

Dependencies: same shared SVE ACLE test infrastructure.

Integration role: companion to `svacle` and `svacgt`, checking that Clang implements “less-than” by flipping operands into the “greater-than” intrinsic family.

Risks: like `svacle`, correctness hinges on operand reversal. Since the emitted intrinsic name is `facgt`, readers must notice the swapped operands to understand why the result still matches `svaclt`.

Study notes: this file and `acle_sve_acle.c` together document Clang’s normalization strategy for absolute floating compares: “less” forms are represented via the corresponding “greater” op with reversed inputs.
