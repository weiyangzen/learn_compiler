# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmullbq.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmullbq.c`
- Purpose: Verifies saturating doubled widening multiply for bottom lanes, with vector-vector, scalar-splat, and masked forms.
- Important symbols/config: `vqdmullbq_*`, `vqdmullbq_m_*`, `vqdmullbq_n_*`, `vqdmullbq_m_n_*`; checks `llvm.arm.mve.vqdmull.*(..., i32 0)` for bottom-half selection and predicated `llvm.arm.mve.vqdmull.predicated.*`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Confirms correct lowering to widened result types (`v4i32`, `v2i64`) and correct predicate width adaptation.
- Risks: The main risk is confusing bottom/top selector bits with the sibling `vqdmulltq` tests; all meaningful behavior differences collapse to that final selector argument.
- Study notes: Compare with `vqdmulltq.c`; this file is the bottom-half (`i32 0`) variant.
