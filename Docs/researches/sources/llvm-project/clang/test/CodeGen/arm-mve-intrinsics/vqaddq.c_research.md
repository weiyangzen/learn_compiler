# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqaddq.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqaddq.c`
- Purpose: Covers saturating add intrinsics for vectors and scalar-splat variants, with masked forms.
- Important symbols/config: `vqaddq_*`, `vqaddq_m_*`, `vqaddq_n_*`, `vqaddq_m_n_*`; unpredicated lowering uses generic LLVM saturation intrinsics `llvm.uadd.sat.*` / `llvm.sadd.sat.*`, while predicated forms use `llvm.arm.mve.qadd.predicated.*` with a signedness flag.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Verifies that Clang prefers target-independent saturation intrinsics for unconditional code but uses MVE-specific predicated intrinsics when masking is required.
- Risks: Mixed use of generic LLVM and target-specific intrinsics means backend changes on either side can affect this test. Scalar-splat forms depend on correct broadcast construction before saturation.
- Study notes: Signedness is encoded both in the generic intrinsic name (`sadd` vs `uadd`) and, for predicated forms, an extra integer mode bit.
