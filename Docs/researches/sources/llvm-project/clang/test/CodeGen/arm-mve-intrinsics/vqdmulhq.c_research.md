# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmulhq.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmulhq.c`
- Purpose: Tests saturating doubled multiply-high intrinsics, including scalar splats and masked forms.
- Important symbols/config: `vqdmulhq_*`, `vqdmulhq_m_*`, `vqdmulhq_n_*`, `vqdmulhq_m_n_*`; unpredicated lowering uses `llvm.arm.mve.vqdmulh.*`, predicated uses `llvm.arm.mve.qdmulh.predicated.*`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Validates both direct vector-vector lowering and vector-scalar broadcast lowering for a saturating, signed-only arithmetic operation.
- Risks: Because only signed variants exist here, accidental unsigned support or wrong intrinsic selection would be a semantic bug. Scalar forms again depend on explicit splat generation.
- Study notes: This is the high-half counterpart to widening doubled multiply tests; unlike plain `vmulq`, these always stay in MVE-specific intrinsic space.
