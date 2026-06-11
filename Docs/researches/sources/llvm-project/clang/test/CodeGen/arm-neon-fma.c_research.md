# Research: sources/llvm-project/clang/test/CodeGen/arm-neon-fma.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-neon-fma.c`
- Purpose: Checks that NEON fused multiply-add intrinsics lower to `llvm.fma` with the correct operand order and scalar broadcast behavior.
- Important symbols/config: `test_fma_order`, `test_fmaq_order`, `test_vfma_n_f32`, `test_vfmaq_n_f32`; target is Thumbv7 hard-float on Cortex-A7.
- Dependencies: `<arm_neon.h>`; `llvm.fma.v2f32` and `llvm.fma.v4f32`; scalar `n` variants build splat vectors with repeated `insertelement`.
- Integration role: Guards the semantic contract that `vfma(accum, lhs, rhs)` maps to `fma(lhs, rhs, accum)`, not another operand permutation.
- Risks: Exact IR contains many bitcasts due to ABI/legalization shape; cleanup changes may alter checks. Only float32 variants are covered.
- Study notes: Operand-order verification is the central value here; the first two tests are stronger than simple intrinsic-presence checks.
