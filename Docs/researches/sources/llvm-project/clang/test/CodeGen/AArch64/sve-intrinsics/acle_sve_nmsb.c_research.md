# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmsb.c

Source group: `group-005137-68a54b961c49`
Grouped report: `Docs/researches/groups/group-005137-68a54b961c49_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmsb.c`
- Purpose: Regression test for `svnmsb*` negative multiply-subtract-by form across vector and scalar-last-operand overloads.
- Important symbols/config: Covers `f16/f32/f64`, `_z/_m/_x`, and `_n_`; `_z/_m` check `llvm.aarch64.sve.fnmsb.*`, while `_x` checks lowering through `llvm.aarch64.sve.fnmls.u.*` with reordered operands.
- Dependencies: `<arm_sve.h>`, predicate conversion intrinsics, scalar splat IR, and FileCheck-generated expectations.
- Integration role: Validates another nontrivial fused-op lowering where the ACLE name may map to a different LLVM intrinsic under `_x` semantics.
- Risks: High susceptibility to operand-order mistakes and semantic confusion between `nmsb`, `nmls`, `nmad`, and `nmla`; `_x` checks hard-code one canonical lowering choice.
- Study notes: Together with `nmad`, this file is useful for studying how Clang encodes mathematically equivalent fused operations by changing intrinsic family plus argument order.
