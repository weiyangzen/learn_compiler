# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmulltq.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmulltq.c`
- Purpose: Top-half companion to `vqdmullbq.c` for saturating doubled widening multiply.
- Important symbols/config: `vqdmulltq_*`, `_m_*`, `_n_*`, `_m_n_*`; unpredicated checks use `llvm.arm.mve.vqdmull.*(..., i32 1)` to indicate top-half lane selection.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Ensures the top-half selector is preserved through vector-vector, scalar, and predicated lowering paths.
- Risks: Minimal structural variation from the bottom-half file makes this a classic duplication-sensitive test; the selector value is the essential assertion.
- Study notes: This pair of files is useful for understanding how MVE encodes half-lane selection in widening arithmetic intrinsics.
