# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon/perm.c

Source group: `group-005112-0d716d295c1b`
Grouped report: `Docs/researches/groups/group-005112-0d716d295c1b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/perm.c`
- Purpose: exhaustive AArch64/ARM NEON codegen regression test for permutation-family intrinsics, mainly `vzip*`, `vuzp*`, and `vtrn*`, including scalar-result variants (`*1`, `*2`) and struct-return variants (`*`, `*q` returning `...x2_t`).
- Important symbols/configuration: `// REQUIRES: aarch64-registered-target || arm-registered-target`; `clang_cc1` runs with `-target-feature +neon`, `-flax-vector-conversions=none`, optional `-fclangir`; LLVM checks run after `mem2reg,sroa,instcombine`, CIR checks match `cir.vec.shuffle`.
- Core lowering pattern: single-result intrinsics lower to one `shufflevector`; pair-return intrinsics lower to two shuffles plus `insertvalue` assembly of the aggregate result. Masks encode the semantic families directly: interleave (`zip`), deinterleave (`uzp`), and transpose (`trn`).
- Type coverage is broad: signed/unsigned integers, `float32/64`, polynomial types (`poly8/16/64`), and `mfloat8`, with repeated checks for 64-bit lanes and full-width `q` vectors.
- Dependencies/integration role: depends on `arm_neon.h` intrinsic declarations and Clang’s AArch64 NEON lowering. This file acts as a spec-like backend contract between ACLE intrinsic names and exact LLVM/CIR shuffle IR.
- Risks: highly repetitive and mask-heavy, so edits are brittle; one wrong lane index silently changes semantics. The mixed bitcast checks in CIR for non-`i8` element types add maintenance overhead. There is also a visible section-comment typo/backtick near the later unzip heading, which suggests manual maintenance pressure.
- Study notes: useful reference for mapping each ACLE permutation intrinsic to exact lane masks. Compare `vzip1` vs `vzip2`, `vuzp1` vs `vuzp2`, and `vtrn1` vs `vtrn2` to see how lower/upper or even/odd lane selection is encoded.
